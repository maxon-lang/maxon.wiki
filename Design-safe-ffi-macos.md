# A foreign type works on arm64-macos as on Windows and Linux (#1012)
STATUS: LANDED cfff31b3 (foreign types run on arm64-macos since 8dee7489)
REV:    1
BASE:   3d3d6a9231, tree clean, 2026-12-25

Issue: [#1012](https://github.com/maxon-lang/maxon/issues/1012), part of #995 ([Design-safe-ffi](Design-safe-ffi), section 7). The pattern
is [Design-safe-ffi-linux](Design-safe-ffi-linux). `rt/` is `runtime/`, `be/` is `maxon-bin/backend/`. The probes ran on macOS 27.3.1,
arm64, alone.

## The problem

```maxon
foreign type Maths has library "/usr/lib/libSystem.B.dylib"
	foreign function cos(x CDouble) returns CDouble
end 'Maths'
```

| target | expected | actual |
|---|---|---|
| arm64-macos | `cos(0.0)` is `1.0`, with the rules and errors of the other targets | E3104 |
| a program with no foreign type that starts no process | the same bytes as before | (must stay so) |

## What the probes showed, where it decides something

| question | measured |
|---|---|
| a plain name in `dlopen` | `DYLD_LIBRARY_PATH`, the current directory, `LC_RPATH`, `/usr/lib` with the shared cache, `DYLD_FALLBACK_LIBRARY_PATH`; the program's directory never |
| an absolute path | `DYLD_LIBRARY_PATH` still comes first, by the file's last name |
| a shared object | sized once only: every second `ftruncate` is EINVAL, from any process; never executable |
| `ftruncate` over `RLIMIT_FSIZE` | ends the process by SIGXFSZ |
| a worker that answers and dies at once | 9,020 of 9,020 answers read, none after its `NOTE_EXIT` |
| a process that C forked | keeps the socket open: its end came 675 ms after the worker's |
| a library whose contents do not match its signature | SIGKILL inside `dlopen`, no text |
| a crash | reported in about 0.2 ms, without waiting for the crash reporter |
| floating-point modes | last on the thread; a trap is SIGILL |
| Apple's stack | scalars and HFAs at their own size and alignment; other records up to 16 bytes at a multiple of 8, padded to 8; larger by address |

## 0. needs-approval (each on its own line)

**needs-approval: `DYLD_LIBRARY_PATH` comes before the program's directory.** The issue's order puts the program's directory first;
dyld takes a file of the same leaf name from `DYLD_LIBRARY_PATH` even for an absolute path (probes 0.1, 1). Only `dlopen("/dev/fd/N")`,
which Apple does not document, avoids it. Recommended: accept and document it, as #1011 states `LD_LIBRARY_PATH` before the program's
directory on Linux. Built if no answer: the plain `dlopen(<directory>/<name>)`, documented.

**needs-approval: the worker's standard input is the null device where the program's is its controlling terminal (Q1).** Section 6 of
the approved design says the worker inherits the standard streams. Inheriting the terminal on macOS either takes the terminal from the
program for as long as a value is open (today's lend), or leaves a worker that reads it stopped for good. Recommended: (b) as ruled
below. Built if no answer: (b).

**needs-approval: case 7 ("the same bytes") holds for a program that starts no process.** A program that starts processes changes by the
kept list in `spawnWith`, exactly as the maintainer accepted for Linux (Design-safe-ffi-linux, open question 1, approved). Built if no
answer: that qualifier, and a by-hand digest comparison of the sample.

## 1. The questions

**Q1. The terminal.** The worker is an attached run in its anchor's group, with no lend: where the program's standard input is the
program's controlling terminal (`sharesTerminal`'s predicate, rt/macos_terminal.maxon:392-395), the worker's input is the null device
(`spawnStdinNone`, rt/subprocess.maxon:596, :627); any other input (pipe, file, a terminal that is not the controlling one) is inherited
as on Linux and Windows. The role ignores SIGTTIN and SIGTTOU before it loads a library, so a library that opens `/dev/tty` gets EIO on
a read and writes as on Linux, and never stops. Output streams are inherited unchanged.
Reason: the only options in which no call can hang and the program keeps its terminal; (b) never depends on C's signal actions, which
(c) does. Keys never reach the worker's background group, which is what Linux obtains by blocking and ignoring them.
- Refused (a), inherit without the lend: a library that reads the terminal is stopped by SIGTTIN and the call never returns.
- Refused (c) alone, SIGTTIN ignored with the terminal as input: a library that installs its own SIGTTIN action is stopped again; kept
  only as the second wall behind (b).
- Refused (d), the worker in the program's group: the anchor cannot end that group at the program's death, so what C started outlives
  the program (issue case 4); macOS has no subreaper (inspirations table, row 37).
- Refused (e), lend the terminal only during a call: another green thread of the program that reads the terminal during a call stops
  the whole program.
- Refused: today's lend (macos_subprocess.maxon:104): the program is in the background while a value is open.

**Q2. The search.** As the issue says: `<program's directory>/<name>` first; only where that file does not exist, `dlopen(<name>)`,
which for a plain name searches `DYLD_LIBRARY_PATH`, the current directory, `LC_RPATH` (a Maxon image has none), the system's
libraries, then the fallbacks; the document names each, the current directory and `DYLD_LIBRARY_PATH` above all. `DYLD_LIBRARY_PATH`
before the program's directory: accepted (section 0, needs-approval). "Does not exist" is decided by `open(<path>)` giving ENOENT and by
nothing else: after a failed `dlopen(<path>)` the worker opens the path; ENOENT goes on to the plain name, any other result is
`libraryNotFound` with dyld's text. `dlopen` flags are `RTLD_NOW | RTLD_LOCAL`, never `RTLD_FIRST`, so `dlsym` of a handle finds what
its needed libraries have. Reason: maintainer ruling 10 ("found the way the system finds it"); the design's own 7.1 table lists the
current directory; `errno` after `dlopen` is 2 for six different failures (probe 2). The race it leaves: a file that appears between
the failed `dlopen` and the `open` gives `libraryNotFound` with "no such file", never another copy.
- Refused (b), leaving the current directory out: no documented call does it; it needs a search of Maxon's own over dyld's
  directories and the shared cache, which is no longer "the way the system finds it", and it would change the issue's order.
- Refused: `dlopen("/dev/fd/N")`: undocumented; "documented calls before undocumented ones".
- Refused: `@executable_path/<name>`: by identity or through a hard link it names another directory than the program's real file
  (probe 3); ruling 3 sends the directory as text.
- Refused: telling "absent" by `errno` after `dlopen`.

**Q3. A library that does not match its signature; a program file overwritten in place.** Both are what the shared code gives today for
a worker that ends during an open, worded by the one place that words it (rt/foreign.maxon:118-130, stdlib/foreign/workerStatus.maxon
`openFailure`): `workerNotStarted("the worker process crashed with code 9 while it loaded the library 'x'")` and `workerNotStarted("the
worker process crashed with code 9 before it answered its start")`. No macOS-only guess is added to the text; LANGUAGE_REFERENCE's
"Foreign Libraries" says that macOS ends with signal 9 a process that maps code whose pages do not match its signature, a library or the
program's own file. A file *replaced* (renamed over, deleted) is refused before the start, as ruled in Q4.
Reason: a SIGKILL is also jetsam's and any user's; a text that names one likely cause is a heuristic, and the error must be a property
of the program; a second, system-specific decider of the text would drift from `openFailure`.
- Refused: `libraryNotFound` for a SIGKILL inside `dlopen`: it claims a fact the program cannot know.
- Refused: a "likely reason" suffix keyed on signal 9 on macOS.
- Refused: a check of the signature before `dlopen` (Security.framework's static code check): a heavy dependency in the worker for one
  cause of one signal.

**Q4. The version and the start.** The version is the build stamp, shared with Linux (rt/foreign.maxon:161-170, checked by the worker
in `servedChecked`). The program finds its file by `presentImagePath` (rt/macos.maxon:608-616: the kernel's record of the running image,
held to its device and inode); 0 there is `workerNotStarted("the program's file was replaced or deleted while it ran")`, the reason in
the words Linux uses for the same case. The worker is started by that path, held at its entry (`POSIX_SPAWN_START_SUSPENDED`) until
`runsImage` (rt/macos_anchor.maxon:232-236) finds the kernel's record of its image to be the program's, then resumed: the one rule the
anchor already follows, so a program that took the path runs no instruction. The directory sent to the worker (ruling 3) is that
path's directory.
Reason: one source for "the program's file" (`presentImagePath`) gives the start, the check and the directory; by path a rename works,
by the held start a replacement is refused before it runs; the stamp then refuses a Maxon image of another build.
- Refused: `csops(CS_OPS_CDHASH)`: not in the public headers.
- Refused: a start by `/.vol/<device>/<inode>`: `_NSGetExecutablePath` and `@executable_path` turn into the volume path or pick another
  hard link (probe 3), and the path start is checked anyway.
- Refused: an unheld start by path: a program that replaced the file would run with the worker's marker until the stamp check.

**Q5. Limits and memory.** Before `ftruncate` the program reads `RLIMIT_FSIZE` (`getrlimit` row exists); a soft limit under the
section's size is `workerNotStarted("the limit of a file's size (ulimit -f) is N bytes, under the M bytes that the worker shares with the
program")`. Every other refusal of a step (`shm_open`, `mmap` under `RLIMIT_AS`, `socketpair` EMFILE, `posix_spawn` EAGAIN) is
`workerNotStarted` naming the call and the system's error, as `foreignStepRefused` does on Linux. `tooLarge` on macOS means only the
structural bound (a call past what the section can hold), as on every system; memory is never refused early: a machine without memory
compresses, swaps, then ends a process by SIGKILL, which reaches the program as `crashed(9)` for the worker. The document says so.
The race of the check: only `setrlimit` by the program itself lowers its limit between the read and `ftruncate`; macOS has no
`prlimit`, and the stdlib offers no `setrlimit` [assumed, not searched].
- Refused: blocking SIGXFSZ around the call: a blocked SIGXFSZ stays pending on the thread and kills the program when unblocked.
- Refused: ignoring SIGXFSZ process-wide in this task: it changes every macOS program's behaviour on a large write and its bytes. Go
  ignores SIGXFSZ in its signal table [Go, not read]; whether Maxon does the same for every program is a new task, not this one's.
- Refused: a `tooLarge` on commit: macOS has no early refusal (probe 4).

**Q6. C's `exit`, `dlerror`, `__error`, signals.** `dlerror` gets an `import macos` row; so do `minherit` (Q8) and any other plain
function the role needs. C's `exit` is looked up once at the role's start by `dlsym(RTLD_DEFAULT, "exit")` into the served record's
exit word, exactly as Windows finds it with `GetProcAddress`, and called through `roleCalled`; the `exit` signature stays the one row
Windows shares (be/foreignstubs.maxon:432-439). The errno place is `__error()` (row exists). Signal actions are set with `__sigaction`
(row exists; SIG_IGN needs no trampoline).
Reason: rows wherever a row can be; `exit` collides with `HostImport.exit` (= `_exit`, ast/imports_gen.maxon:649).
- Refused: changing the generator's case naming: renames `HostImport.exit` on every target for one function.
- Refused: `workerImport` rows for macOS: the generator refuses them for a system whose programs import from libraries
  (docs/COMPILER.md:2041).

**Q7. Floating-point modes.** FPCR is never written by the stub, before or after a call, on any system: C's modes are C's state across
the calls of one worker, as in any C program, and no Maxon value is computed under them because a scalar `CFloat` is converted in the
program (the Linux finding). A float trap that C enables ends the worker with `crashed(4)` (SIGILL) on arm64-macos; the document says so.
Reason: Windows and Linux reset neither MXCSR nor FPCR (no write of either in be/foreignstubs*.maxon or rt/foreign*.maxon); resetting
would break a library that sets its rounding in an init call.
- Refused: FPCR = 0 before each call (probe 9's recommendation): changes C's semantics, differs from Windows and Linux.
- Note: the arm64 stub still narrows with `fcvt` in the worker (be/foreignstubs_arm64.maxon:313-316) and foreignfloats.maxon:1-2 says so;
  the Linux task's landing moves that into the program. The macOS stub takes whatever that landing leaves: one emitter, two systems.

**Q8. What escapes.** The worker ends as every run's child does: `close` and `foreignGivenBack` go through `runTreeEnded`
(rt/macos_subprocess.maxon:318-336), which lists the child by its id first and adopts by the tree's one rule, so a worker that called
`setsid` and its live children are ended there; at the program's death the anchor ends its group. A process that left the group, or a
worker that did, outlives a program that dies: the limit of every run on macOS (rt/Process.maxon:5431-5440, inspirations table, row 37), which
the document states beside the Linux and Windows promise. The role itself never leaves the group.
- Refused: a walk by parent unique ids in the anchor at the program's death: it would change the anchor for every run, and the ids of
  deeper descendants are lost once a link ends (probe 8); if wanted, a new task on the run machinery for all runs.

**Q9. The tests' library.** A Mach-O writer, `tests/support/dylibs.maxon`, the counterpart of `tests/support/dlls.maxon` and of Linux's
`tests/support/sharedobjects.maxon`: an arm64 dylib of one `__TEXT` segment, `LC_ID_DYLIB`, `LC_UUID`, `LC_BUILD_VERSION`, an exports
trie, and an ad-hoc `LC_CODE_SIGNATURE` hashed with `stdlib/crypto/sha2`. The functions' machine code is one table shared with
`sharedobjects.maxon` where the code is the same (AAPCS64 registers, HFAs, records, results through x8); each body is clang's code for
the C in the comment above it, so the code is an oracle independent of the stub. Functions: `which_copy` (returns a number of the
test's choice: cases 2, 3); one of eleven or more arguments of `int8, int16, int8, int32, float, int8, double, int64, uint8, bool` that
returns a checksum of each argument weighted by its position (case 1 against real code); records of 3, 5, 12, 16 bytes and one aligned
to 16 after a byte (word-aligned on the stack); HFAs of 1 to 4 floats and of 2 and 4 doubles, member-aligned on the stack; a record of 24
bytes by address; a record result through x8; and a variant whose signature page is wrong (Q3). A tests/run program reaches it by
writing it where the case wants it: beside a copy of its own executable (`Process.executablePath`), in the current directory, or in a
directory named by `DYLD_LIBRARY_PATH`.
Reason: the approved Linux design refused "checked-in `.so` files or a C compiler in tests" (no binaries in tests; no runner support);
a tests/run program runs in a scratch directory and has no way to reach a checked-in file (the test survey section 4); `libSystem` and every
system library live in the shared cache, so no copy exists to put beside a program.
- Refused: a checked-in, clang-built dylib (the option the task named): no runner support, and the Linux ruling.
- Refused: hand-written callee code derived from Maxon's own table: it would share the stub's mistakes.

**Q10. Landings.** Two landings, as Linux's stages: A, the stubs, the entry's role, the runtime and the kept list, proven by runtime-tier
tests that call the runtime directly while E3104 still refuses; B, after the Linux task's last landing is on main: the rules, the
library, the tests' dylib writer, every case, the documents. Pieces in section 5. A goes `--earlier` only if it is known
that the Linux landing touches none of its files; otherwise A's runtime and stub pieces start from main after it (section 5).

**Q11. The wait.** A kqueue of the value's own, made at the open: `EVFILT_READ` on the program's socket end and `EVFILT_PROC` with
`NOTE_EXIT | NOTE_EXITSTATUS` on the worker's id, added while the worker is still held at its entry (Q4), so ESRCH can only mean that it
ended; ESRCH is then read as "ended" and the status taken by `waitpid` (the program is the worker's parent; the anchor is no parent,
rt/macos_anchor.maxon head). The program waits by `kevent` between `enterBlocking` and `exitBlocking`, as Linux waits by `ppoll`. On
`NOTE_EXIT` the socket is read once more before the end is reported, and a wake and an end in one wait report the wake first. The
status comes from the run's own wait (`childWaited`), never from the filter's data, so one place owns the worker's exit status. The
program's end of the socket is non-blocking, so a wake never blocks (EAGAIN means a wake is already unread, which counts as sent); the
worker's end blocks. Both ends get `SO_NOSIGPIPE`.
Reason: the same shape as Linux (Go's `cgocall` under `entersyscall` [Go, not read]); the socket's end is no sign of the worker's end,
since a process C forked holds it (probe 8: 675 ms late); probe 6's 9,020 runs show an answer never follows its `NOTE_EXIT`.
- Refused: the scheduler's event queue: a second door into the scheduler for one subsystem, and a different contract from Linux's.
- Refused: two pipes (2.6 us against 4.7): two more descriptors on the kept list and a second wake path for 2 us on a call the design
  accepts as costly (ruling 6).

## 2. Questions not asked, ruled

**U1. SIGPIPE.** `SO_NOSIGPIPE` on both sockets, set by the program before the start. The worker's SIGPIPE action stays at the default
that C expects, as `SETSIGDEF` leaves it. Resolves the source survey's "missing 1". Refused: ignoring SIGPIPE in the worker (C and its children
would inherit it); `MSG_NOSIGNAL` (macOS has none). Go's `net` sets `SO_NOSIGPIPE` on darwin sockets [Go, not read].

**U2. The role's context.** The role writes of the main context what Windows' role writes (be/entry.maxon:748-750, the stack root),
through one emitted helper both use; no signal stack and no fault actions (a crash of C takes the default action). The role-reach check
exempts macOS as it exempts Windows, by a `match` on `TargetSystem` naming every member (be/rolereach.maxon:176 is an `if`).

**U3. The worker's own settings, at the role's start, before any library:** its pid kept; `minherit(VM_INHERIT_NONE)` on its mapping of
the section; `setrlimit(RLIMIT_CORE, 0)`; SIGTTIN and SIGTTOU ignored (Q1); `fstat` of the section is its layout's size or the worker
refuses. After every return from C, and before any reply or wake, `getpid()` is compared with the kept pid; a child of a fork that
returned into the worker's code `_exit`s at once with no reply and no wake. Reason: the Linux findings, and probe 8 (1.2 ns; `minherit`
makes a forked child's touch of the section its own SIGSEGV). Refused: `pthread_atfork` (misses `vfork` and `__fork`).

**U4. Cores.** The worker writes no core (`RLIMIT_CORE` 0), so a crash of C costs no seconds whatever `ulimit -c` says. The program's own
core, which only an attachable image under `ulimit -c` writes (codesign.maxon:1-6, driver.maxon:39-42, 346-349), holds the whole section:
macOS has no flag that keeps a shared mapping out (probe 5); the document says so. The crash reporter is left as it is: its report of
a crash of C is the user's, and it costs ~7 ms per GiB touched. Refused: setting the worker's crash port to null.

**U5. The section.** `shm_open` with `O_CREAT | O_EXCL | O_RDWR`, a name of at most 31 bytes from the program's pid and the worker's
number; EEXIST tries the next number, a bounded number of times, then `workerNotStarted`; `shm_unlink` at once after the open, before
`ftruncate`; sized once to the layout's size; passed by descriptor on the kept list. The race left: a SIGKILL of the program between
`shm_open` and `shm_unlink` leaves a named object until the next boot; no documented anonymous `shm_open` exists on macOS.

**U6. The kept list is one POSIX function.** `keepInChild` and the run record's word move from linux_subprocess.maxon into the shared
POSIX run code, with Linux's precondition (an open fd above the standard streams, close-on-exec,
rt/linux_subprocess.maxon:159-166); macOS's `spawnWith` places each kept fd at its own number (`addinherit_np`) after the streams.
The callers make their fds satisfy the precondition (`F_DUPFD_CLOEXEC` from 3 where the system gave a lower number) instead of
reaching the panic, on Linux too: a program whose standard input is closed would get fd 0 from `socketpair` [assumed reachable: the
worker checks; if it is, it is a defect fixed in this landing, named in the commit]. Go's `forkAndExecInChild1` moves low fds up
before its `dup2` pass for the same reason [Go, not read].

**U7. Variadic functions.** Apple passes variadic arguments on the stack; a variadic C function declared with a fixed signature gets
garbage silently. Variadic functions do not cross (be/foreignstubs_arm64.maxon:7-9); the document says that declaring one with a fixed
signature is wrong, and wrong visibly on arm64-macos. The tests/run case that calls `printf` (a-record-crosses-to-c-with-the-layout...)
uses a non-variadic function on macOS.

**U8. Library validation (ruling 7 kept).** The system's text is reported unchanged; the document gives the remedy
(`com.apple.security.cs.disable-library-validation`, or a library of the same team) and says that a hardened program ignores the
`DYLD_` variables and relative paths. No text is keyed on dyld's words.

**U9. The seven rulings given.** None is refuted. Ruling 1 holds in the runtime's existing shape (the program spawns the worker into the
anchor's group; the anchor is no parent), which avoids both problems probe 0.2 found with an anchor that is the parent. Ruling 2 gains
U2's preconditions. Ruling 3's directory is `presentImagePath`'s, never `_NSGetExecutablePath`'s.

## 3. The approach

1. Entry (ruling 2): `emitArm64MacosEntry` takes `servesForeign`; after `pthread_setspecific` of the main context it calls the role,
   which reads argv through `rtProcessStart`, returns for any other start, and otherwise never returns (`rt.serveForeign`). No signal
   stack, no fault actions; the stack root written as Windows' role writes it (U2).
2. Program side, rt/macos_foreign.maxon (new): `foreignStarted` = `presentImagePath` (Q4) + `RLIMIT_FSIZE` check (Q5) + shm section (U5)
   + socket pair with `SO_NOSIGPIPE` (U1) + `rt.startRequest` of an attached run, input null where it is the controlling terminal (Q1),
   section and socket on the kept list (U6), held at its entry until `runsImage`, its kqueue filled, then resumed (Q4, Q11).
3. Wait (Q11): the value's own kqueue, `kevent` between `enterBlocking`/`exitBlocking`, last read after `NOTE_EXIT`, status by the run.
4. Worker side: U3's settings; `foreignLibraryIn` = Q2's order with `open`'s ENOENT as the only "absent"; `dlerror` row; `exit` by
   `dlsym(RTLD_DEFAULT)`; errno place `__error`.
5. Stubs (ruling 5): the AAPCS64 emitter gains Apple's stack stores (each piece its own bytes at its own offset, HFA members 4 or 8 apart,
   nothing split, 16-aligned records at an odd register) from the existing table (be/foreignconventions.maxon:195-202, :314-346).
**Shared with Linux, one place each:** rt/foreign.maxon (the reply loop, handshake, stamp, texts), rt/foreignfloats.maxon,
stdlib/foreign (`openFailure` words every open failure), the convention table, the AAPCS64 emitter (one walk, a system argument), the
kept list (U6), the POSIX pieces of the worker that macOS would repeat (argv numbers, `servedFd`, the gone test, the wake bytes, the fork
check) moved into one POSIX file rather than copied, the E3104 target list, the machine code of the tests' libraries.
**macOS's alone:** the entry branch after the context; shm instead of memfd and seals; the kqueue wait; the held start by path; the
null input for the terminal; `SO_NOSIGPIPE`; `minherit`; `RLIMIT_CORE` 0; Apple's stack packing; the Mach-O container of the tests'
dylib and its signature.
**Learned from:** Go's `Cmd.ExtraFiles` (kept list), `cgocall` (blocking wait), `os/exec`'s null device for a nil `Stdin`
(inspirations table, row 79), `net`'s `SO_NOSIGPIPE` on darwin, `forkAndExecInChild1`'s fd passes [Go, not read: vendor/go absent]. Go never
re-executes itself and has no counterpart for the held start or the stamp. purego (ebitengine) implements Apple's packed stack
arguments for darwin/arm64 without cgo [not read; a candidate source the table should list]. The old compiler (385da0e54d^) had no
foreign worker; its Mach-O writer and ad-hoc signer (maxon-bin/Compiler/Targets/Macos/MachOWriter.maxon, MachOEntitlement.maxon) are
the model of the tests' dylib writer, as codesign.maxon:1 already names them.

## 4. Acceptance

Every row of landing B is red today because E3104 refuses the program (maxon-bin/check/foreign.maxon:4-11) and the case's marker holds
arm64-macos out; other reasons are added. Rows of landing A are runtime-tier and backend tests, red because the stub and role refuse
macOS (be/foreignstubs_arm64.maxon:67-75, be/foreignstubs.maxon:420-439, be/entry.maxon:153, :200-208) and no macOS worker file exists.

| # | case | file | asserts | also red because |
|---|---|---|---|---|
| A1 | issue 1 | maxon-bin/backend/foreignstubs_arm64.maxtest (replaces :507-513) | Apple goldens: scalars at 0,2,4,8,12,16,24,32,40,41; records at 8,24,40,64,96; HFAs at 4,24,48; 24 bytes by address at 8; no split; odd-register 16-aligned record; narrow stores `strb`/`strh`/`str w` | the refusal is pinned |
| A2 | R | maxon-bin/backend/rolereach.maxtest, foreignstubs.maxtest | the macOS role passes the check (context allowed); macOS role table has `exit` | `hasForeignRole` false on macOS |
| A3 | entry | maxon-bin/backend/start_arm64.maxtest | a macOS image that serves foreign types branches after `pthread_setspecific`, before the main stack | `emitRuntime` panics |
| A4 | 7 / 22 | maxon-bin/driver/foreignimages.maxtest (new arm64-macos test) + by-hand digest | plain image: no worker symbol, no worker-only import; calling image: both; digest sample identical for programs that start no process | calling image cannot link |
| A5 | 1, 6 | tests/runtime/a-foreign-worker-on-macos-answers-and-calls-c.maxon (new) | `strlen`, `close(-1)` errno 9, `getpid` differs, `pthread_main_np()` 1, `getrlimit(RLIMIT_CORE)` 0 in the worker | no macOS worker |
| A6 | 4, 12, 20 | tests/runtime/a-foreign-worker-on-macos-ends-with-its-program-and-is-never-one-by-hand.maxon | SIGKILL of the program during a call: worker and `sh -c 'sleep 600 &'` gone; marker by hand exits 127, `main` does not run | same |
| A7 | 5, 17, Q3, Q5 | tests/runtime/a-foreign-worker-on-macos-that-cannot-start-says-why.maxon | file renamed over: `workerNotStarted` naming it; another stamp refused; `ulimit -f` under the section names the limit; file overwritten in place: crashed 9 before its start | same |
| A8 | 6, 7, U3 | tests/runtime/a-foreign-worker-on-macos-that-dies-says-how.maxon | crashed 11, 6, 9; exited 7, 0; a fork in C returning in the child: the child sends nothing, the parent's reply is read; `NOTE_EXIT` after a reply keeps the reply | same |
| A9 | 13, Q1 | tests/runtime/a-foreign-worker-on-macos-leaves-the-terminal-to-its-program.maxon | under a pty: the program's group stays in front while a value is open; the worker reads end of input; SIGINT to the program's group during a call: the watch sees it, the call returns its result | same |
| A10 | 16 | tests/runtime/a-foreign-worker-s-section-on-macos-keeps-its-size.maxon | the worker's `ftruncate` is EINVAL; PROT_EXEC is dropped; the program goes on | same (beyond the issue's table: the safety rests on it) |
| A11 | 19 | tests/runtime/a-foreign-worker-on-macos-leaves-nothing-behind.maxon | 200 opens, calls, closes and failed opens: fds (`proc_pidinfo` fd list), regions, children and the shm names unchanged | `Held` is Linux-only |
| B1 | E3104 | tests/errors (the E3104 case as the Linux landing leaves it), tests/servers safeffi cases | macOS accepted; wasm32-wasi still E3104, message from the one list | macOS refused |
| B2 | 1, 3-8, 11, 14, 15, 21, 23 | the Linux landing's tests/run and tests/runtime foreign cases, marker widened, names under `#if os` | the Linux answers; 5: `wcslen` is 3; `CLong` 64 | markers |
| B3 | 2, 3, Q2 | tests/run/a-foreign-library-is-found-where-macos-looks-for-one.maxon (new, `native-only: executable`) | written dylib beside a copy of the program: found by absolute, relative, PATH and symlink starts; only in cwd: found; in `DYLD_LIBRARY_PATH` and beside: the variable's; a non-library beside with a good one in cwd: `libraryNotFound` with dyld's text; a name with `/` from cwd | no dylib writer |
| B4 | Q3 | same file | a dylib with a wrong page hash: `workerNotStarted` "crashed with code 9 while it loaded" | same |
| B5 | T3, 1 | tests/run/a-record-crosses-to-c-on-macos-packed-on-the-stack-as-apple-says.maxon (new) | the checksum function of eleven narrow arguments; records and HFAs on the stack and in registers; 24 bytes by address; x8 result | same |

## 5. The pieces

Landing A (E3104 still refusing; one commit). Before it starts, the Linux landing's file list is known: a piece below that
shares a file with it waits for that landing on main. Likely shared: rt/foreign.maxon, rt/linux_foreign.maxon (fork check),
be/foreignstubs_arm64.maxon and rt/foreignfloats.maxon (the CFloat move), be/abi.tsv, tests/support/runtime/foreigners.maxon, docs/COMPILER.md.

| piece | owns alone | depends on | green by | beside others | model |
|---|---|---|---|---|---|
| A-P1 tables | be/abi.tsv (rows `dlerror`, `minherit`; constants SO_NOSIGPIPE, RLIMIT_CORE/FSIZE, VM_INHERIT_NONE, NOTE_EXITSTATUS, O_EXCL, START_SUSPENDED if absent), ir/runtime_entries.tsv (`missing` drops macos for the foreign rows), ast/builtins_raw.tsv (`on=` adds macos), generated files | none | `./tools/gate.sh generate` clean; `maxon test tools/gen/abi` | yes | Sonnet |
| A-P2 stubs | be/foreignstubs_arm64.maxon, be/foreignstubs_arm64.maxtest, be/foreignconventions.maxtest (rows only if missing) | none (Linux CFloat move if it touches these) | `maxon test maxon-bin/backend --filter=maxon-bin/backend/foreignstubs_arm64.maxtest` and `--filter=maxon-bin/backend/foreignconventions.maxtest` | yes | **Opus**: goldens derived from the table the emitter reads agree with a wrong emitter; they must be held to probe q10's clang assembly instruction by instruction |
| A-P3 entry and image | be/entry_macos.maxon, be/entry.maxon (panic removed, `rtForeignWorkers` global for arm64Macos, shared role-context helper), be/foreignstubs.maxon (`hasForeignRole`, role table), be/rolereach.maxon, be/start_arm64.maxtest, be/rolereach.maxtest, be/foreignstubs.maxtest, driver/foreignimages.maxtest | A-P1 | `maxon test maxon-bin/backend --filter=` the three maxtests; `maxon test maxon-bin/driver --filter=maxon-bin/driver/foreignimages.maxtest` | yes | Sonnet |
| A-P4 kept list | rt/subprocess.maxon (run word), rt/posix_subprocess or the shared POSIX run file (`keepInChild`), rt/linux_subprocess.maxon (moved out), rt/macos_subprocess.maxon (`spawnWith`, held start, null input where terminal) | none | the macOS and Linux run and anchor cases of tests/library and tests/run (`maxon test tests/library --filter=<each>`), on arm64-macos and arm64-linux | yes | Sonnet |
| A-P5 runtime | rt/macos_foreign.maxon (new), the POSIX worker file folded out of rt/linux_foreign.maxon, rt/foreign.maxon and rt/foreignfloats.maxon guards, rt/startroles.maxon, rt/README.md, tools/waits/waits.tsv rows, tools/dupes rows | A-P1, A-P3, A-P4 | A-P6's cases | no (centre) | **Opus**: the wait's ordering (held start, ESRCH, last read, wake first), the fork check, the shm lifecycle and the runtime rule that names Go's mechanism per change |
| A-P6 runtime cases | tests/support/runtime/foreigners.maxon (macOS branch: `stubOf` by `dlsym`/`dlerror`, `workerPid`, `Held` by `proc_pidinfo`), tests/runtime A5-A11 (new files) | A-P5 to go green; written beside it | `maxon test tests/runtime --filter=tests/runtime/<each>` on arm64-macos; Linux's runtime cases on arm64-linux unchanged | written in parallel | Sonnet |
| A-P7 documents | docs/COMPILER.md (stub paragraph :6145-6152 no longer "refuses macOS", roles :9097-9107, system files :6160-6162) | the Linux landing on main | `./tools/gate.sh site` clean | last | Sonnet |

Landing B (after the Linux landing and landing A are on main; one commit):

| piece | owns alone | depends on | green by | beside others | model |
|---|---|---|---|---|---|
| B-P1 rules | ast/foreign.maxon (the target list), check/foreign.maxon message, ast/foreigncrossing.maxon, driver/safeffi.maxon (macOS arm), diag/codes.tsv E3104 | A | tests/errors E3104 case; `maxon test tests/servers --filter=<safeffi cases>` | yes | Sonnet |
| B-P2 library | stdlib/foreign/* (`#if` adds macOS; `WideText` UTF-32; `windowsError` Windows only) | A | `maxon test maxon-bin/driver --filter=maxon-bin/driver/stdlibreference.maxtest` | yes | Sonnet |
| B-P3 tests' dylib | tests/support/dylibs.maxon (new); the code table it shares with tests/support/sharedobjects.maxon | Linux landing | a tests/run case that writes `which_copy` and opens it | yes | **Opus**: dyld refuses a malformed image or signature with terse text on one OS version; the code bodies must be clang's |
| B-P4 run cases | tests/run B2-B5, the variadic `printf` case (U7) | B-P1, B-P2, B-P3 | `maxon test tests/run --filter=<each>` on arm64-macos, then the same on x64-windows and arm64-linux | no | Sonnet |
| B-P5 runtime widening | the existing tests/runtime foreign cases' markers and `#if` bodies | B-P1 | `maxon test tests/runtime --filter=<each>` | yes | Sonnet |
| B-P6 documents | docs/LANGUAGE_REFERENCE.md "Foreign Libraries" (targets, search with cwd and `DYLD_LIBRARY_PATH`, the hardened-program note, codes 4 and 9, memory, cores, what escapes, widths), docs/COMPILER.md, docs/SUBSET.md:16, docs/DIFFERENCES.md:2146, docs/CLI_REFERENCE.md:354-356, comments of stdlib/foreign | B-P1, B-P2 | `./tools/gate.sh site` clean | yes | Sonnet |

No release note in either landing: nothing a release compiled changes (E3104 is lifted, not added).

## 6. Risks for the one review at the end

1. Apple's stack packing: a store of 8 bytes where a piece has 1, 2 or 4 overwrites its neighbour silently; goldens and emitter read one
   table, so check A1 against probe q10's clang assembly, and B5 against real code.
2. The wait: the filter added after the worker could end; a reply lost after `NOTE_EXIT`; the end read from the socket's close; a
   status read from two places; a wake that can block.
3. The search: "absent" decided by anything but `open`'s ENOENT; `RTLD_FIRST`; the directory from `_NSGetExecutablePath`.
4. The kept list in `spawnWith`: action order against the stream `dup2`s, fds under 3, and the bytes of every process-starting program.
5. The terminal: the null input chosen for any terminal rather than the controlling one; the program's group left in the background.
6. The role: reaching `reaperAtStart`, fault actions or the signal stack; `RLIMIT_CORE`, `minherit` and the pid check after every
   return from C, not only some.
7. The shm lifecycle: a name left linked on an error path; a second `ftruncate` assumed to work; the worker not checking the size.
8. Bytes of a program with no foreign type, and a duplicate of linux_foreign.maxon left in macos_foreign.maxon instead of the POSIX file.

## 8. Assumed without reading

Go's sources (all [Go, not read] marks) and purego; that the stdlib has no `setrlimit`; that a Maxon program can close its standard input
(U6); that the Linux landing moves the CFloat conversion and the fork check (they are not on main's tip); everything the probes did not
run on macOS 13 to 26.

## 9. Amendments

All of 2026-12-25, none of them a change of the approach.

- **`safeffi check` judges the declared library and no other** (8dee7489). The plan had it follow dyld through every library that is needed.
  Each review found more of dyld's cases, so it now reads the file that the loader is certain to take for the declared name, and says of a
  needed library that it cannot place that it was not read. A function is `found`, `missing` (certain), or `not found`: in no file read, with
  the nearest name and the libraries that it may come from. `not found` is a finding too, with exit code 1. The same on Windows, Linux and
  macOS, but a DLL's imports are not named, since Windows looks for a function in the one module alone.
- **The end of the thread that serves** (the last landing). Where C ends that thread by `pthread_exit` or a cancel while other threads of the
  library live, macOS tells nobody, and the call waited. The destructor of a pthread key ends the worker, and the program is told `exited(0)`.
  The other threads get a second to end first. `docs/COMPILER.md` states the limits, a bare `bsdthread_terminate` among them.
- **The same on Linux** (e7aeca12, 2ce39103, 7e347c37). Three faults of the watch over that thread, found beside the work on macOS: newer
  kernels refused it, an `execve` in another thread of the library was taken for the end, and a watch that began within the worker's own
  `execve` was over at once.
- **Descriptors and the terminal** (a43f3427, 26c41308, 7b18b868, ab4ce947). A library cannot take the worker's descriptors or handles, and a
  program has its terminal back from a library that took it.

**Left:** callbacks. C can call a function of the program on x64-windows alone. For arm64-macos the code that C enters the program by
(`rt.foreign.slots`) is not written, nor are the cases of the runtime's tier that call back.
