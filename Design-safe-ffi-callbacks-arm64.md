# C calls back into Maxon on arm64, macOS and Linux (#1060)
STATUS: APPROVED 2026-12-25
REV:    1
BASE:   8905ec4eec (callbacks on x64 Windows and x64 Linux, not on main yet), 2026-12-25

The language, its rules and its diagnostics are #1020's and do not change. Statements marked RUN were seen in small models of the slot's frame
in C and assembly, on macOS 27.3 and on arm64 Linux (glibc 2.41, 2.43); no worker of Maxon's has answered a callback on arm64 yet.

## 1. The problem

`try c.qsort(values, count: 4, width: 4, compare: function(_, a, b) gives -1 if a.value < b.value else 1)` sorts on x64-windows, and is E3104 on
arm64-macos and arm64-linux. Expected: it sorts there too, and so do the cases of #1020 that are not Windows' own.

## 2. Facts

- The runtime behind a slot (`runtime/foreigncallbacks.maxon`, `foreignentry.maxon`) already compiles for every system, and one table classifies a
  signature for both directions, AAPCS64 and Apple's packing included (`backend/foreignconventions.maxon`, `callbacksteps.maxon`).
- What arm64 lacks: the code that C enters by (`rt.foreign.slots`), and `hasCallbacks`.
- The internal convention keeps x19 to x28 and d8 to d15, the same registers that C wants kept (`backend/targets.tsv`).
- `.eh_frame` for Linux exists with rows for arm64 (`backend/frametable.maxon`). The Mach-O image has no unwind table.
- No support of the tests has arm64 code that calls a function pointer in a library, save what is recorded for x64 Linux's cases.

## 3. The approach

**The slot: one emitter for both systems**, `foreignslots_arm64.maxon`. A stub is `movz x16, #slot; b entry`, 8 bytes, so x30 stays C's. The entry
begins `stp x29, x30, [sp, #-16]!; mov x29, sp`, as the frame table's row says, writes x0 to x7, v0 to v7 and x8 into the record, calls
`rt.foreign.entered`, and gives back x0, x1 and d0 to d3. It saves no callee-saved register. It saves FPCR and puts it back. It never touches x18.
Apple's narrow stack parameters differ in the table of steps alone. High bits of a narrow parameter are not trusted on either system.

**A thread that the library made** is refused as on x64: the worker ends, and the program is told `protocolBroken`. C sees nothing: its process is gone.

**C that leaves a callback.** The bound is: never a wrong answer. The check of the depth and the thread, as a nested call returns, is enough for that
on both systems (RUN: 6,000 random libraries on each, no wrong answer). The tables decide only what the program is told:

| Way out | arm64-linux | arm64-macos |
|---|---|---|
| `longjmp`, every form | `protocolBroken`, at the next callback or as the call returns | the same |
| a C++ or Objective-C exception | `protocolBroken` at once, by the personality (RUN) | the same with a table (RUN); `crashed(6)` without one |
| `pthread_exit`, a cancel | glibc: `protocolBroken`, a forced unwind (RUN). musl: `exited(0)` (read) | `exited(0)`, by the key's destructor of cfff31b3: nothing unwinds (RUN) |
| `exit`, `abort`, a fault | as without a callback | the same |

macOS gets the table: #1060 asks for `protocolBroken`, and Apple's unwinder reads Linux's rows unchanged as `__eh_frame` (RUN), so one writer serves
both. Where a macOS older than the one probed does not read it, the throw ends in `crashed(6)`.

**Stated limit.** After a `longjmp` out of a nested call, C may call back before the depth is checked, from a place on the stack that does not lie over the
abandoned frame. The program's function then runs at each such call back, with what it does, until the call that was left fails with `protocolBroken`. No answer of C's is taken.

**The order of memory.** Every request, answer, callback and nested call is published by a release store of its number and read after an acquire
load of it (`stlr`, `ldar`); the word of a sleeper is a compare-and-swap with both. Nothing is added. The handshake before a sleep
stores its own flag and then loads the other side's word, so that load must be `ldar`, never `ldapr`, which may pass the store. The acceptance reads the instructions once, and runs the
nested calls and the wakes repeatedly, natively on both.

**Growing stacks land first.** All entries of C into compiled code use that work's emitter: the slot's entry, the personality, and the destructor
of the key on macOS. The slot must work on a stack that the runtime never saw, so its record is one for such a stack, made in the entry, and the refusal of another
thread stays in one place, in `foreignEntered`.

**Rejected.** An emitter for each system: the entry has no difference between them. No table on macOS: safe, and cheaper, but the program is told of a crash
where C++ threw. Compact `__unwind_info`: smaller, and a second writer. Refusing a foreign thread in the entry's own code: a second place for one rule.

## 4. The pieces, one landing

| | Piece | Needs |
|---|---|---|
| 1 | The slot on arm64-linux, `hasCallbacks`, its cases unmarked | the callbacks of x64 |
| 2 | The same on arm64-macos; the cases name macOS' libraries | 1 |
| 3 | `__eh_frame` in the Mach-O image, and the ways out | 2 |
| 4 | The cases that no system has yet (section 5) and their C | beside 2 and 3 |
| 5 | The entries by the emitter of growing stacks | that work on main |

One review of the whole before the landing. Nothing of it is visible earlier.

Files: `backend/foreignslots_arm64.maxon` (new), `backend.maxon`, `linker.maxon`, `macho.maxon`, `rolereach.maxon`, `ast/foreign.maxon`, `ast/builtins_raw.tsv`,
`ir/runtime_entries.tsv`, `arm64.tsv` (FPCR), the foreign files of `runtime/`, `fuzz/foreign.maxon`, `diag/codes.tsv`, `tests/`, `docs/LANGUAGE_REFERENCE.md`, `docs/COMPILER.md`.

## 5. Acceptance

All red today, by E3104 or for want of the code.

- `qsort` of libSystem and of glibc with a closure, first; then every case of #1020 that is not Windows' own, natively on both. The output is the same save where a value is the
  system's: the code of a crash, the units of a wide text.
- New, on both: more than 8 floats and more than 8 integers; narrow parameters on the stack; records of floats by value, as parameter and result, and records over 16 bytes;
  d8 to d15, x19 to x28 and FPCR as C left them; a callback on a thread of C's; `longjmp`, a C++ exception and `pthread_exit` out of a nested call;
  a sort of 10,000 numbers (its case comes with the callbacks of x64, and is unmarked here).
- A program whose foreign types have no callback has the same bytes before and after: held by symbols in `driver/foreignimages.maxtest`, whose list of targets
  grows, and compared once by bytes.

## 9. Amendments

- 2026-12-25: after a jump that the overlap does not see, the function runs at each call back until the left call fails, not once more (seen on x64: three of three).
