# A panic prints its calls

**STATUS: LANDED 5142413b** (2026-12-23, maxon-lang/maxon#915; the offsets at ba4dad50, the terminal of a program that `run` or `execute` starts at 07287796).

A program that ends by a panic, a fault or a fatal error prints the calls that led there as offsets, with the build ID. When its `.mxdbg` sidecar is beside it, it names them too. The executable carries no names.

**Cause.** The runtime writes stacks in three spellings: absolute addresses with a `diag_base=` line (the dump), the same with the base in a header (the sanitizer), and absolute addresses with no base (a panic in a program with the scheduler), which nothing can name. A program without the scheduler prints no stack. One writer replaces all three.

## 1. The text

Run directly with the sidecar beside it, or under `maxon run`:

```
panic at main.maxon:5: processValue: negative input, got -3
stack trace, build 3f9c21aa04be7710
main thread: 0x5a1f 0x5a92 0x5b1c 0x2b45
main thread:
  in export::processValue at main.maxon:5:3
  in export::main at main.maxon:11:11
```

Without the sidecar the last three lines are absent.

- **Numbers** are offsets from the start of the code, innermost first. They repeat from run to run and reveal no load address.
- **A return address is printed less one**, so that every number is a plain code offset, which `--symbolize` takes. This replaces the `(interrupted)` mark.
- **An address outside the program** prints as `outside`.
- **The build ID** is the sidecar's, the first 8 bytes of the code's SHA-256. The link stamps it in every executable, also with `--no-debug-info`, so that the two builds stay the same byte for byte.
- **With the scheduler**, each green thread has its header, then its offsets. All offsets come first, then the names, thread by thread.
- **The SIGQUIT dump and the sanitizer's sections** use the same writer, and `diag_base=` leaves both.
- **The fault line keeps** `rip=… diag_base=…`: a fault may be in a system library, where an offset means nothing.

Refused: absolute addresses with a base, which differ in each run; one line for each address, which prints a long listing twice.

## 2. Depth

The innermost 50 calls, `...N left out...`, then the outermost 50, as Go does: the outer half shows how a recursion began. The walk counts first and then prints. A stack overflow prints its fault line, then this.

## 3. Which endings print it

- All that go through the fatal door: a panic, a failed check of the runtime, a fault, a fatal error, a runtime abort, a report of the sanitizer.
- Not a range failure or an overflow that `try` handles: it is an error, not a panic.
- Not `lockFatal` or a second fault inside the door, which use nothing of the runtime.
- The main thread of a program without a scheduler prints as `main thread`. With a scheduler the failing green thread comes first and the others are still listed.
- A service's handler shows its own stack, not its sender's.
- A chunk of a parallel loop shows the loop's caller only where the caller ran the chunk. Otherwise the caller is listed as another thread.
- A failure on a thread of the scheduler prints that thread's stack as `runtime stack`. A deadlock does not.

## 4. Safety

- Each frame record must be aligned, inside the stack and above the last. For the running stack the lower bound is the stack pointer, so that a bad frame pointer cannot reach pages that are not committed.
- The fatal door calls the walk through its address, so that the cipher routines that wipe the stack below them do not grow.
- **A leaf without a frame:** its caller is not in the chain. On a fault the runtime also prints the likely return address, marked `?` (x30 on arm64; on x64 the first code address in the few words at the stack pointer). Naming drops it where the sidecar says that the function had made its frame. What is left: an x64 leaf that saved a register which holds a code address may show a wrong caller.
- **A stop inside the stack switch.** `rt.stackSwitch` loads the new stack's pointer before its frame pointer and, on arm64, before its return. Where the stopped pc is in the switch, by the trace facts, and the stack pointer equals the pointer of the record the thread's context names, the walk takes that record's frame pointer and the word at the stack pointer as the return. The debugger's walk applies the same rule from the sidecar's figures. In a dump, the writer's own green thread, where the writer stands on its own thread stack, is listed from its switch record, as Go's `tracebacksomeothers` lists the M's `curg`. A return to `rt.greenStart`'s first instruction is no call's and is listed as itself.
- **Inlined calls** share one offset, and the names show each on its own line.
- **Drop and copy routines that the compiler makes** end in a jump to the next one, which holds a long chain of drops to one frame, so an earlier one leaves no entry. Every function of the program is there.
- **One gate** lets the ending in once: a second failure inside it, a panic or a fault, and a SIGQUIT that comes meanwhile, do not enter it again.

## 5. Names

**The ending program names its own calls. `run`, `execute` and `test` have no naming of their own.** The child keeps its own standard error, a terminal included, so nothing is held back or reordered.

- **Lookup.** Format version 16 is enough: functions, line rows and inline ranges are records of a fixed size in the order of the code, searched by halves.
- **Method.** Ask the system for the executable's path, add `.mxdbg`, check the magic, the version and the build ID, then read at offsets through one page taken from the system. Neither the program's heap nor the failing stack is used. Every offset, length and chain is bounded.
- **Refused: mapping the file.** A file that is cut short or goes away would then fault.
- **Failures.** Missing, unreadable, cut short or of another format version: the offsets alone, with no message. Of another build: one line that says so. The offsets are already written.
- **A broken process heap on Windows.** Opening a file may use that heap, which is not Maxon's, and fault. The door then writes its last line and ends with 2.
- **Time.** About 20 reads a frame. Naming stops after 2 seconds. One read that never returns cannot be interrupted.
- **What is shown.** Calls of the runtime and those the compiler makes are hidden, unless nothing else would remain. `--symbolize` shows all.
- **`maxon debug --symbolize`** takes the quoted text. It refuses a sidecar of another build with exit 1 and names both IDs.
- **`execute`** writes a sidecar beside its temporary executable and deletes both.

**A shipped sidecar gives away** the names of functions, types, fields and locals, file names, constant data with the text of string literals, and the absolute path of the build directory, which often holds a user's name. It holds no source text. The documentation says so: shipping it is a choice, and keeping it back for `--symbolize` works as well.

**wasm32-wasi** prints no trace: WASI gives a program no way to read its own stack.

## 6. Tests

- The spec runner discards no trace. Every native case that panics must show a well-formed one: the build ID of its executable, at least one offset, all inside the code.
- The `Stack trace:` blocks of the specs stay and are compared. Those cases are built with debug info, and the names of the functions must match in order.
- **An independent check:** on each native target the debugger's backtrace at a panic equals the names printed.
- The interpreter prints its line only.

## 7. Size

Estimates for a hello world, in the code and constants added:

| | now | offsets | with names |
|---|---|---|---|
| x64-windows | 26,624 | +1.5 KB | +3.5 KB |
| x64-linux | 12,656 | +1.3 KB | +3.3 KB |
| arm64-linux | 16,744 | +1.8 KB | +4.5 KB |
| arm64-macos | 50,056 | as arm64-linux; the file may grow by a page of 16 KB | the same |

The limits, past which the design is looked at again: 2 KB (x64) and 2.5 KB (arm64) for the offsets, 4 KB and 5 KB in total. The cost does not grow with the program, and a program that does not panic runs nothing for it.

**Why not an option:** nobody knows beforehand which program will fail, a program shipped without the option would never name its calls, and the tools would need a second way with runtime code of its own. **Why not names in the executable:** they add 7% to a program, and 14% to 19% with line numbers.

## 8. Landings

1. **One writer of traces, with offsets and the build ID.**
2. **The program names its own calls.** The offsets of the format that the runtime reads are generated from the same table as the writer's.
3. **#972: the stop inside the stack switch**, at 7be0ecc6.

Standard error after a panic changes with the first, which owes a release note. `Fix:` compare the panic's first line only.
