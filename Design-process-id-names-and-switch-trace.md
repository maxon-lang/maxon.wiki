# One owner spells a process id in names, and a trace keeps its callers through a stack switch

STATUS: STAGE 3/4 LANDED 7be0ecc6696b78f6318ad223dd1df5f5953f98ff (A1 5a9f61b8, A2b fa32b098, B 7be0ecc6; A2a waits for a seed)
REV:    1
BASE:   ff09453f3c, tree clean, 2026-12-24

Issues: maxon-lang/maxon#707 (stages A1, A2a, A2b) and maxon-lang/maxon#972 (stage B).

## 1. The problem

**#707.** A process id written in a file name is ten zero-filled digits, so that a sweep can read the owner back and a name's
length never follows the id. The library has no public door to that spelling, so it is copied. The same holds for the owner part
`<space>-<id>` of a name: a test that needs the name of another process copies the space tag too.

**#972.** `rt.stackSwitch` loads the new stack pointer before the new frame pointer and, on arm64, before the return address. The
runtime's trace of a thread stopped between them reads registers of two stacks: it lists too few callers, and on arm64 it can list a
return of the old stack, which the issue says cannot happen.

## 2. Facts

- The library's owner is internal: `pidTag` and `PidSpace.ownerOf` (stdlib/system/pidspace/PidSpace.maxon:104-125). Copies:
  `Directory.createTemporary` (Directory.maxon:45-52, 171), `ast.processTag` (maxon-bin/ast/outputs.maxon:110-112, used by
  driver/launch.maxon:143), tests/servers/harness/Host.maxon:49-75 and 127-143, one tests/modules case and several `.maxtest` files.
  tools/benchrun, tools/convert and tools/gate/sys, which the issue names, hold no copy.
- The runtime takes an id of 1 to 2147483647 (runtime/Process.maxon:44-51), ten digits at most. `Pid` is declared 0 to u64.max.
- `traceFrames`, `failingStart` and `traceLikely` (runtime/trace.maxon) and `stoppedOnGreen` (runtime/dump.maxon) each read the
  stopped registers, and none knows the switch. Naming the switch's address in the runtime would make every program count as using
  the scheduler (maxon-bin/backend/start.maxon:18-33).

## 3. The approach

**#707**

- `Process.idForName(pid Pid) returns String`: ten zero-filled digits of any process's id. It panics outside 1 to 2147483647, so it
  makes no name its reader refuses.
- `Process.idFromName(field String) returns Pid throws parsable.ParseError`: its exact inverse. Any other width or byte is
  `invalidFormat`; 0 or a value past the range is `outOfRange`.
- `pidspace.entryNameOf(prefix String, pid Pid) returns String`: `<prefix><space>-<id>` for any process of this pid space.
- All three compile on every target. `Process.id()` stays refused on wasm32-wasi.

Refused: making `pidTag` and `ownerOf` public (`Directory` lies below pidspace); members on `Pid` (no brand of the library has an
extension of its own); a type for a tagged name; an `Option` from the reader (#613 removes it); a width of 20 (a segment name would
pass 31 bytes).

**#972**

- One reader of the stopped frame in runtime/trace.maxon. Where the pc is in `rt.stackSwitch` and the stack pointer equals the one of
  the record the thread's context names, the frame pointer is that record's and the return is the word at the stack pointer.
- The runtime and the debugger's walk apply this one rule over the same rows of `abi.tsv`. A table of the switch's instructions is not
  needed: the comparison is exact at each of them.
- The switch's range and `rt.greenStart`'s entry reach the trace as three words of the trace facts, which the linker writes and which
  make no stub live.
- Two siblings go with it: every return becomes a listed place through `placeOfCall`, so a stack that has not run lists
  `rt.greenStart` and not the function before it; and a dump lists the writer's own green thread from its switch record instead of
  as "running on another thread".

Refused: naming the switch's address in the trace; the code map, which does not tell the stubs apart; Go's stop at a routine that
writes the stack pointer, since the record holds what the walk needs, as in Go's `systemstack` case.

## 4. Blast radius

| Stage | Files |
|---|---|
| A1 | stdlib `Process.maxon`, `PidSpace.maxon`, `Directory.maxon` and their tests; specs/process-id.md; docs/STDLIB_REFERENCE.md |
| A2a | maxon-bin/ast/outputs.maxon, driver/launch.maxon; tools/gate/sys/machinelock.maxon (a sentinel 0); docs/COMPILER.md |
| A2b | `PidSpace.maxon`; tests/servers/harness and its users; one tests/modules case; the `.maxtest` copies; docs/STDLIB_REFERENCE.md |
| B | abi.tsv, backend/linker.maxon, generated layouts; runtime/trace.maxon, runtime/dump.maxon; docs/COMPILER.md, docs/CLI_REFERENCE.md |

## 5. Obligations

Generated files by `gate generate`; site pages by `sync-docs`; both architectures through one runtime source. No diagnostic. A1 owes a
release note: a program's own `extension Process` with `idForName` or `idFromName` is `E3942`. B changes what a dump lists in a narrow window. B's commit gives the hello-world size change
against the limits of [Design-panic-trace](Design-panic-trace).

## 6. Acceptance

| Stage | Case | Red today because |
|---|---|---|
| A1 | Process.maxtest: ids round-trip in ten digits; a malformed or out-of-range field throws the named error | no such members |
| A1 | specs/process-id.md: the round trip on every target, wasm32-wasi too; an id of 0 panics | no such members |
| A2a | `ast.processTag` is gone; the tracking token uses `Process.idForName` | the copy exists |
| A2b | no `:010` spelling of a process id is left in tests/, maxon-bin/ or stdlib/; every moved test asserts what it did | the copies exist |
| B | one tests/runtime case, registers made over real records: each stop point in both directions, a stack that has not run, the writer's own green thread | the frame pointer or return is the other stack's, or the wrong place is listed |

## 7. Staging

Four landings. A1 lands alone before the seed renewal and depends on nothing. B depends on nothing. A2b depends on A1 only. A2a
waits for the renewed seed, which compiles maxon-bin (the seed wall).

## 8. Open questions

1. Approve the three names and the staging.
2. Not part of this work: `Pid` could be declared 1 to 2147483647, which makes the panic of `idForName` unreachable. That breaks
   programs that keep 0 in a `Pid`, and is a decision of its own.

## 9. Amendments

- A1: a release note is owed (section 5), where the plan said none.
- A1: a system does give an id that `idForName` refuses: `Process.list` answers 0 for macOS's kernel_task and for a missing parent.
  No process of id 0 can be opened, and the reference says so.
- B: a dump lists the writer's own green thread from its switch record only where the writer stands on its own thread stack. In
  another signal's handler the record may be an old one.
