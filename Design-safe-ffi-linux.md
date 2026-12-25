# A foreign type works on x64-linux and arm64-linux as on x64-windows (#1011)
STATUS: LANDED 2026-12-25 at ed144a42
REV:    1
BASE:   83a666fc, tree clean, 2026-12-25

Issue: [#1011](https://github.com/maxon-lang/maxon/issues/1011), part of #995 ([Design-safe-ffi](Design-safe-ffi), section 7).
Paths are from the repository's root; `rt/` is `runtime/`, `be/` is `maxon-bin/backend/`. Go's paths are under `src/` of Go 1.27.5.
**[EXT]** knowledge from outside the repository, not run here. **[INF]** inferred from the code, not run.

## 1. The problem

```maxon
foreign type Maths has library "libm.so.6"
	foreign function cos(x CDouble) returns CDouble
end 'Maths'
```

| target | expected | actual |
|---|---|---|
| x64-linux, arm64-linux | `cos(0.0)` is `1.0`, with the rules and errors of x64-windows | E3104: a foreign type runs only on x64-windows |
| a program with no foreign type | the same bytes as before | (must stay so) |

## 2a. Source facts

**The first probe** (a hand-written `ET_EXEC` with ruling 5's dynamic section, no interpreter):

| loader | started directly | dlopen beside the program, `cos`, errno | `$ORIGIN` by absolute and relative paths | bare path | through a symlink | a shipped library needing another |
|---|---|---|---|---|---|---|
| glibc 2.39 x64 | static | pass | pass | fails | not found | fails |
| glibc 2.31 x64 (chroot) | static | pass | pass | fails | not found | fails |
| musl 1.2.4 x64 (Ubuntu's package) | static | pass | pass | pass | not found | pass |
| glibc 2.31 arm64 (qemu-user) | static | pass | pass | fails | not found | fails |
| musl 1.2.4 arm64 (qemu-user) | static | pass | pass | pass | not found | pass |

Taking one item away: without `DT_HASH` musl crashes; without `DT_NEEDED libdl.so.2` glibc 2.31 cannot bind `dlopen`; without
`DT_RELAENT` glibc crashes; without `PT_GNU_STACK` glibc's stacks are executable on x64; `DT_STRSZ` and `DT_SYMENT` were not
needed; no version records are needed. `LD_LIBRARY_PATH` comes before the program's directory with `DT_RUNPATH`. Not run: an arm64
kernel, glibc 2.32 to 2.38, Alpine (its mirror was unreachable), musl other than 1.2.4.

**The code today:**
- The shared worker side allocates (`foreignRoomOf`, rt/foreign.maxon:641-655, through `allocUncounted`, rt/heap.maxon:282,
  which reads the thread context), refuses through `refuse` (rt/startroles.maxon:96-99) and calls `exit` by `__Raw.callHost1`
  (rt/foreign.maxon:529), which on Linux goes through `rt.hostCall` (be/workerstack.maxon:22-29), which reads the context.
  On Windows the role runs after the context is set (be/entry.maxon:258-274). In the Linux worker the context word is libc's.
- A not-found reply carries a 32-bit code only (rt/foreign.maxon:370-400).
- `foreignRoom` commits through `usedPages` (rt/foreign.maxon:107-116), which does nothing on Linux (rt/linux.maxon:289-291).
- The run machinery keeps the relay, the pidfd and the child's streams across the reaper's exec (rt/linux_subprocess.maxon:471-478);
  the reaper closes its own copies after its child starts (rt/linux_reaper.maxon:333, :480). Every run goes through
  `rt.startRequest` (rt/subprocess.maxon:1725), whose reach links the reaper (maxon-bin/ir/linkswaps.maxon:231).
- The relay's records are read by the run's own look, `childExitSeen` (rt/linux_subprocess.maxon:674-701); the event queue only wakes.
- ELF images are static `ET_EXEC` with three `PT_LOAD` and no imports (be/elf.maxon:1-16; be/linker.maxon:1303-1310).
- The System V and AAPCS64 rows of the table of conventions exist (be/foreignconventions.maxon:249-348); the x64 stub code is
  Win64's (be/foreignstubs_x64.maxon:126, :221-222, :309-322); no arm64 stub code exists (be/foreignstubs.maxon:104-122).
- The link already walks code fixups and refuses what it cannot bound (`StackDepths`, be/linker.maxon:1048-1095).
- The link already computes a build id from the patched code (be/linker.maxon:555, be/lines.maxon:108-115) and stamps it into
  some images (be/linker.maxon:1001-1008).

## 2b. Spec surface

- No spec under `specs/` declares a foreign type. Every case is in `tests/` and `maxon-bin/**/*.maxtest`.
- 53 files under `tests/` declare one; 38 hold out `x64-linux, arm64-linux` by `unsupported-targets`. One case pins E3104:
  tests/errors/a-foreign-type-is-refused-on-every-target-but-x64-windows.maxon.
- Owning neighbours: tests/run/a-foreign-type-calls-the-functions-of-its-c-library.maxon (case 1), a-crash-or-an-exit-of-c-...
  (6, 7), the-open-of-a-foreign-type-finds-... (8), a-foreign-library-is-found-where-windows-looks-for-one.maxon (9, 10),
  a-foreign-worker-writes-its-output-... (12, 14, 20), a-text-of-c-... (15); tests/runtime foreign cases (13, 16, 19, 21);
  maxon-bin/driver/foreignimages.maxtest (22); be/foreignstubs_x64.maxtest and be/foreignconventions.maxtest (2).
- tests/support/dlls.maxon writes Windows DLLs from bytes, "since no test has a C compiler"; Linux has no counterpart.

## 3. The approach

**The worker is the program's own image started through the system's loader.** An image with a foreign type gets a dynamic
section and no interpreter: static when the user starts it, dynamic when the loader does. Its entry branches into the role
before the thread context is set, and the role runs inside `__libc_start_main`.

1. **One link check owns "the role needs no thread context".** A code section is flagged where the backend writes a read of
   the context (three helpers). The link walks every code fixup from the role's entry and from the table of stubs and refuses
   a flagged section, naming the chain. The shared worker code is made to pass: it takes memory from raw mappings, calls C
   only through stubs (the `exit` stub too) and refuses by a system function that writes with a raw system call. Windows uses
   the same shared code.
2. **One text road.** A not-found reply may carry a text of at most 4096 bytes, written and read as a call's text is, by one
   bounded reader. `open` is a handshake: the worker checks the section's layout and the program's build stamp, then answers
   request 0; a refusal writes its reason there.
3. **The start is a run.** The program makes a sealed `memfd` of the section's size and a socket pair, finds its own path by
   `readlink("/proc/self/exe")` checked against the running file's inode, picks the first loader present, and starts it
   through `rt.startRequest` with the memfd and its socket end on the run's kept list (Go's `Cmd.ExtraFiles`). The reaper ends
   the worker and everything it started when the program ends; `close` ends them too, as a job does on Windows.
4. **Commits by `fallocate`**, retried on EINTR, so memory the kernel refuses is `tooLarge` and never a SIGBUS.
5. **The image:** `DT_NEEDED` libc, libdl, libpthread; `DT_RUNPATH $ORIGIN`; symbols, strings, `DT_HASH`, `DT_RELA` with
   `DT_RELAENT`, one `GLOB_DAT` per import; `PT_GNU_STACK` without execute; fixed base. The imports and their C signatures are
   one table, which gives both the ELF import list and the role's stubs.
6. **Stubs:** one walk over a call's pieces with an emitter per processor (Win64, System V, AAPCS64). Narrow arguments are
   extended to 32 bits by their sign.
7. **E3104** is written from one list of targets; `CLong` comes from the target; `WideText` is UTF-32 on Linux; `lastError` has
   no `windowsError` off Windows.

What it adopts and from where: Go's `Cmd.ExtraFiles` (os/exec/exec.go:238-243) for the kept list; Go's `cgocall` under
`entersyscall` for the wait (already rt/foreign.maxon:328-330); Go's `ignoringEINTR` (os/file_posix.go:261); Go's
`os.Executable` reads `/proc/self/exe` (os/executable_procfs.go:25-27) but trims ` (deleted)`, which Maxon names as an error
instead; Go's ELF writer always writes `DT_HASH` and `PT_GNU_STACK` (cmd/link/internal/ld/elf.go:1016, :2088) and uses
`DT_RUNPATH` (:1569); Go's compiler proves `nowritebarrierrec` over the call graph (cmd/compile/internal/ssagen/nowb.go:54-85),
the model for the role-reach check. The old compiler (385da0e54d^) wrote a static fixed-base ELF with "no GOT, no relocation
section" (maxon-bin/Compiler/Targets/Linux/ElfWriter.maxon:11, :238) and had no foreign calls; the image keeps its fixed base and
adds only words the loader writes.

**Rejected:**

| alternative | why not |
|---|---|
| a second reply loop for Linux | two loops drift; the version check is to be shared |
| a fake thread context written into libc's `fs` or `tpidr_el0` | libc owns them |
| a fixed text field in the section head | a second reader and a second bound |
| `argv[0]` or `PATH` for the program's path | a bare name fails under glibc; a symlink gives the wrong `$ORIGIN` |
| hashing the code at each open | costs time; the link's stamp is the same fact |
| `DT_RPATH` | searched before `LD_LIBRARY_PATH` |
| a link swap for the kept list | replaces whole functions; would not keep the bytes and duplicates `execChild` |
| SCM_RIGHTS over a socket that is the worker's stdin | takes the library's standard input |
| `PR_SET_PDEATHSIG` or a watching thread | follows the thread that started the child; a second mechanism |
| `shmCreate` | publishes a name and needs `/dev/shm` |
| reading the relay's records in the foreign wait | two readers of one ordered stream |
| checked-in `.so` files or a C compiler in tests | no binaries in tests; no runner support |

## 4. Blast radius

Landing 1 (x64): be/abi.tsv and generated files; maxon-bin/ir/runtime_entries.tsv; maxon-bin/ast/builtins_raw.tsv; be/elf.maxon;
maxon-bin/target/elf.maxon (constants); be/linker.maxon; be/entry_linux.maxon; be/entry.maxon; be/foreignstubs.maxon;
be/foreignstubs_x64.maxon; be/foreignconventions.maxon; be/rolereach.maxon (new); be/unit.maxon; be/isel.maxon; be/green.maxon;
be/green_arm64.maxon; rt/linux_foreign.maxon (new); rt/foreign.maxon; rt/foreignfloats.maxon; rt/windows_foreign.maxon;
rt/startroles.maxon; rt/linux_subprocess.maxon; rt/linux_reaper.maxon; rt/README.md; tests.

Landing 2 (arm64): be/foreignstubs_arm64.maxon (new); be/arm64.tsv and generated; be/asm_arm64.maxon; be/foreignstubs.maxon;
be/entry_arm64.maxon; be/entry.maxon; be/elf.maxon; tests.

Landing 3: maxon-bin/ast/foreign.maxon; maxon-bin/ast/foreigncrossing.maxon; maxon-bin/check/foreign.maxon;
maxon-bin/ir/foreignvalues.maxon; maxon-bin/resolve/resolve.maxon; maxon-bin/diag/codes.tsv; stdlib/foreign/*;
tests/support/sharedobjects.maxon (new); tests/run, tests/runtime, tests/errors, tests/modules, tests/servers foreign cases;
docs.

Partition into pieces, each with its own files: landing 1 in seven (tables; image; entry; stubs; role-reach check; runtime;
kept list), landing 2 in two (stubs; entry and image), landing 3 in seven (rules; library; record library; run cases;
runtime cases; other cases; documents).

## 5. Obligations

- Cross-target arms: `#if os(Windows) or os(Linux)` around the shared worker files and the library's two files; every `match`
  on `EntryStub`, `TargetSystem` and arch names each member.
- Diagnostics: no new code. E3104's message and description name the targets from one list.
- `runtime/`: a new system file; the shared contract changes for Windows too. Each change to waking, waiting, process start
  and signals names the Go file and function it copies.
- Generated files: be/abi.tsv, be/arm64.tsv, runtime_entries.tsv, builtins_raw.tsv, codes.tsv, then `gate generate`.
- Documents, in landing 3: "Foreign Libraries" of docs/LANGUAGE_REFERENCE.md (targets, search, codes, last error, `WideText`,
  widths, samples under `#if`, and that a shipped library needing another carries its own `$ORIGIN` runpath under glibc),
  docs/COMPILER.md (the start through the loader, the dynamic section, the role-reach check), docs/SUBSET.md,
  docs/DIFFERENCES.md, E3104's description, the comments of `stdlib/foreign`; `gate site`.
- No release note: the feature is new on these targets.
- For #993: its entry check and area take set the same flag, and the role's functions are marked as needing no check.
- For #612: its self-relocation comes after the role's branch, and never writes the import words.

## 6. Acceptance

Each case on x64-linux and arm64-linux unless it says otherwise; red today because E3104 refuses the program or the case
holds Linux out.

| # | where | asserts |
|---|---|---|
| 1 | tests/run, case 1's neighbour | `cos(0.0)`, `pow(2.0, 10.0)`, `atoi("-5")` |
| 2 | be/foreignstubs_x64.maxtest, be/foreignstubs_arm64.maxtest (new); tests/run | System V and AAPCS64 goldens; `fmaf`, `ldexpf` |
| 3 | tests/run | results of every width; `outOfRange` outside a subtype |
| 4 | tests/run | `getenv` set and unset; `nullPointer` for `String` |
| 5 | tests/run | `wcslen(WideText.from("aé😀"))` is 3 here, 4 on Windows |
| 6, 7 | tests/run | `crashed(11)`, `ended`, exit 0; `crashed(6)`; `exited(7)` |
| 8 | tests/run | `libraryNotFound` with the loader's text; `symbolNotFound` |
| 9, 10 | tests/run, new | a library written by the test, found beside the program by absolute, relative and `PATH` starts, not from the current directory alone, found in `LD_LIBRARY_PATH`; a non-library gives the loader's text |
| 11 | tests/run | a green thread counts during `sleep(1)` |
| 12 | tests/run | SIGKILL of the program ends the worker and `sleep 100 &` |
| 13 | tests/runtime | SIGINT to the group: the watch sees it; the call returns its result |
| 14 | tests/run | `puts` then `close()` into a pipe: the text arrives |
| 15 | tests/run | 100 MiB to `strlen`; past the section: `tooLarge` |
| 16 | tests/runtime | the worker's `ftruncate` of the section is refused; the program goes on |
| 17 | tests/run | the program's file replaced, then `open`: `workerNotStarted` naming it; the worker's stamp check by a patched copy |
| 18 | tests/runtime | no loader under the start's root: `workerNotStarted` naming each path; the program goes on |
| 19 | tests/runtime | many opens, calls, closes and failed opens leave no fd, mapping or process |
| 20 | tests/runtime | the marker by hand exits 127; `main` does not run |
| 21 | tests/runtime, tests/run | 2,000 random replies, and a C function writing random bytes |
| 22 | maxon-bin/driver/foreignimages.maxtest; one comparison at the last landing | a plain Linux image has three program headers, no dynamic section, no worker symbol; same bytes for a program that starts no process |
| 23 | the Windows foreign cases | stay green |
| 24 | by hand, musl | cases 1, 4, 6, 7, 9, 12 |
| T3 | tests/run with tests/support/sharedobjects.maxon and libc/libm | System V eightbytes (INTEGER, SSE, mixed, past 16 bytes, two-register and hidden results); AAPCS64 HFAs of 2, 3, 4 and a record of 5 floats; arrays, `sets` parameters, C's pointers, functions that fail |
| R | be/rolereach.maxtest | the role's code passes; a root reaching a flagged section is refused with its chain |

## 7. Staging

**3 STAGES — the maintainer's ruling.** (1) x64: the image, the start, the runtime and System V stubs,
proven by runtime-tier tests that call the runtime directly while E3104 still refuses programs. (2) arm64: the same, with the
AAPCS64 stubs. (3) E3104 opened for both, the library, every case, documents. Stages 1 and 2 keep E3104, so a program cannot
reach the new code; stage 1 does change the Windows worker's shared code and the start of Linux runs, so Windows' foreign cases
run before it lands.

## 8. Open questions

1. Case 22: a program that starts processes differs by the kept list's word and loop. Recommended: accept, as written in §6.
2. Under glibc a shipped library that needs another shipped library is not found beside the program. Recommended: document it.
3. Case 18 pinned below `open` (a root parameter of the start) rather than by hiding the loaders. Recommended: accept.

4. The version check compares the link's build stamp, not a digest computed at each open. Recommended: accept.
5. Case 9 uses a library the test writes, not a copy of `libm.so.6`. Recommended: accept.

## 9. Amendments

- 2026-12-25: ruling 5 gains `DT_RELAENT`, `DT_STRSZ` and `DT_SYMENT` (the probe: glibc crashes without the first).
- 2026-12-25: ruling 4's digest is the link's build stamp of the code, read from memory.


## 10. Functions that C calls (x64-linux)

Built for x64-windows and x64-linux, and not on main yet. The language and its rules are section 4 of
[Design-safe-ffi](Design-safe-ffi). arm64 is separate work: [Design-safe-ffi-callbacks-arm64](Design-safe-ffi-callbacks-arm64).

- **The slots** are those of Windows. C calls the program through the same table of stubs on both systems. The link holds
  that their code reaches no thread context, since the worker has none.
- **The entry** saves the registers that C's callee keeps and tells where they are, so that a walk from a callback, or from a
  signal handler within the entry, finds C's frame.
- **The frames.** The image describes the frames of its code as C's unwinder reads them, in an `.eh_frame` and its header,
  which a `PT_GNU_EH_FRAME` names. An image whose program gives C no function has neither.
- **Leaving a callback.** An exception, or glibc's forced unwind (`pthread_exit`, a cancel), out of a callback ends the worker
  with the protocol error. musl's `pthread_exit` unwinds nothing and ends it with `exited(0)`.
- **A signal handler** may call back while C runs and at no other time. A `vfork` child may not call back, nor may a `fork`
  child: the call ends that process.
- **Cost:** about 1.3 us a callback where C calls again at once, a system call included.

**As landed (2026-12-25), against revision 1:** landing 1 went in three parts (kept descriptors, compiler, runtime); the build ID covers code alone, so two programs that differ only in constants share it; the worker is started with the keys of the terminal blocked; its record is a page that a fork wipes; the section is left out of cores; an open asks for a memfd that is never executable; the layout of the section is version 5.
