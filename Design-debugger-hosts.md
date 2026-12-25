# The debugger runs on arm64 macOS beside x64 Windows (maxon-lang/maxon#408, the macOS member)
STATUS: LANDED 0f2addf04e0fd6027385d2e7492401abb1fccac8
REV:    1
BASE:   b45de20a5, tree clean, 2026-12-12

## 1. The problem

On arm64 macOS, `maxon debug <exe>` and `maxon dap` refused every session with
`debug: a debug session runs on x64-windows only, and this compiler runs on arm64-macos`. You could build a program with
debug info there, symbolize an offset and dump the sidecar, but you could not stop it, step it or read its locals. A fault
line's `rip=` could not be symbolized either, because macOS slides every image and the line did not say where the image
was loaded. Expected: the batch session, the conversation, the MCP debug tools and the DAP adapter all run on arm64 macOS,
and every fault line can be symbolized on every target.

## 2a. Source facts (at BASE)

- Every instruction-set decision the debugger made was x64's, spread over five files:
  - the trap was a one-byte `0xCC`;
  - the longest instruction was 15 bytes;
  - a call was detected by `sp` falling one word;
  - the top frame was unwound by scanning for `push rbp`/`ret` bytes;
  - registers were the Windows CONTEXT, read through free functions;
  - the break-in thread and the TEB slot were Windows's.
- `hostChoice` served only Windows. `unservedHost` named x64-windows only.
- The fault line was `panic: <words> at rip=0x<address>`, and `--symbolize` mapped `rip` against the sidecar's image base.

## 2b. Spec-surface facts

- `tools/gate/suites/debuginfo.maxon` ran its sessions on `suite.host.windows()` alone.
- `tests/servers/mcp/DebugSession.maxon`'s `sessionsRun()` took the compiler's own refusal to mean "this host is not
  served". A host that refused wrongly would therefore have passed every case.

## 3. The approach

- **One instruction-set seam.** `debugger/isa.maxon` holds every per-architecture decision as an exhaustive `match` over
  `ast.TargetArch`: the trap bytes and width, the instruction start, call detection, the "has returned" test, the
  top-frame return and the caller's frame record. `registers.maxon` holds one host-neutral register file, which each host
  decodes. The host artifacts belong to the host that makes them: Windows's injected break-in thread and its TEB.
  - Refused: a macOS host that translates into the x64 engine, for example one that turns a one-byte trap write into a
    `brk`. Every later reader of that face would believe the engine's traps are one byte long.
- **The macOS host drives the program through its Mach task, inside the compiler** (`debugger/host_macos.maxon`, over
  `stdlib/system/debuggee/Mach.maxon` and `runtime/macos_debuggee.maxon`):
  - it spawns the program `POSIX_SPAWN_START_SUSPENDED` and takes it with `task_for_pid`;
  - it claims the task's exception ports;
  - it reads and writes threads with `thread_get_state`/`thread_set_state`, and arms a single step through
    `ARM_DEBUG_STATE64`;
  - it writes traps into private copies of the code's pages;
  - it stops the whole program with `task_suspend`.
  - Refused: gdb-remote through Apple's `debugserver`. That needs an external tool, and it owns the trap bytes. It also
    answers nothing while the program runs, which made the old compiler carry a "borrowed stop" around every access.
- **Every OS resource of `stdlib/system/debuggee` is owned by a `nativeDrop` type.** The exception claim is
  `__ManagedExceptionClaim`, a record the runtime allocates. It holds its own send right to the task, the claimed port and
  the ports it replaced. Its last owner's drop puts the task's exception ports back, gives back every saved right and the
  port's rights, then the task's right. `release()` only does the same earlier.
  - Refused: a release that only `close()` performs, and a bare receive-right handle. A drop that freed the receive right
    alone would leak the saved send rights, and it would leave the debuggee's exception ports aimed at a dead name.
- **The attachable copy.** A delivered build never carries `get-task-allow`. The macOS host launches a copy that it
  re-signs attachable through the one signer (`backend/codesign.maxon`). The copy sits beside the original and is removed
  at the session's end. The process's scratch registry holds it, so the end of an order removes it as well. A later start
  in that directory sweeps the copy of a session that ended without removing it.
  - Refused: signing every debug-info build attachable, which would deliver an entitlement, and re-signing the user's file
    in place.
- **The served hosts are pinned in the tests** (x64-windows, arm64-macos). They are never inferred from the compiler's own
  refusal. The refusal lists the hosts `hostChoice` serves:
  `debug: a debug session runs on x64-windows and arm64-macos, and this compiler runs on <target>`.
- **A fault line carries the runtime address of the code's start.** The line is
  `panic: <words> at rip=0x<16 hex> diag_base=0x<16 hex>`. `diag_base` is the address of the linker's reserved symbol
  `rt.codeStart`, which resolves to the text section's start. `--symbolize <exe> rip=0x... diag_base=0x...` maps every
  `rip` against its one base. It refuses a `rip` with no base, two bases, a base with no `rip`, and a `rip` below its base.
  - The suite's pinned-PE workaround on Windows is gone.
- **An arm64 walk needs every frame's size.** A caller's stack pointer is found by the frame's size, so every function the
  backend writes by hand builds its frame record through `arm64EnterFrame`, which also describes the frame:
  - rt.runMain, rt.mainAlone, the routines, the handlers and the thread start;
  - `rt.asyncPreempt` records its own 784-byte frame.

  x64's walk follows the frame-pointer chain, so x64's stubs need no description, and its backtrace ends at
  `rt.mainGreen`, where arm64's goes on to `rt.entry`. The suite counts the runtime frames below main per architecture.
- **A stop in the system's code.** A program paused while idle stands in libSystem. `DebugHost.keepsFrameRecords` says
  whether the host's system keeps a valid frame-record chain. Apple's arm64 ABI does, and x64 Windows's libraries do not.
  Where it does, the walk climbs the records back to the program's frame.
- **The runtime's own signal trampoline.** On macOS every signal the runtime and the entry stub install goes through
  libsystem_kernel's `__sigaction` and names `rt.sigreturn`, so every instruction of a delivery is the program's code. The
  trampoline keeps the ucontext in a slot under its frame record (`macosTrampolineContextBelow`) until `__sigreturn`, and
  describes its frame.
  - Refused: walking libSystem's `_sigtramp`. Its frame is not the program's to describe, and a pause that stopped a
    thread in it walked from a stale link register (12 of 3000 pauses).
- **The signal-frame walk.** The walk recognises `rt.sigreturn` by name and goes on at the registers the ucontext holds:
  from the delivered register (x4) while the trampoline is in its prologue, from its slot after. A frame read from
  registers keeps them (`contextSeed`), and a walk of another system's `rt.sigreturn` panics.
- **The stopper writes rt.asyncPreempt's resume slot** (#669 names the stub's shape). `resumeAt` is the one stop of every
  system: it writes the stopped address into the word below the stopped stack pointer before the thread runs the stub's
  first instruction, so the stack is true from there for the debugger, a sampler and a crash dump. Windows asks
  `VirtualQuery` of the slot's page and writes only into a committed page that is not the guard page; otherwise it leaves
  the thread running for its next ask, counted as `guarded`. The stub's frame and prologue are abi.tsv rows the backend
  and the debugger read, and an arm64 walk in the stub's prologue steps to the stopped code; x64's needs no step.
  - Refused: the walk reading the slot as the stub found it. A probe showed it held the previous stop's address until
    the stub's body wrote it, a stale but plausible line.
- **The scheduler answer.** A pause of a preempted spin stands in spin, or, when every thread stands in the scheduler,
  answers paused-in-no-program-code (ruling 221-c6-sched). Standing in spin means spin is the stop's first frame of the
  program: a pause can stop the delivery itself, and the stop's own frame is then rt.sigreturn, rt.preemptHandler or
  rt.asyncPreempt, with spin below it (14 of 3000 pauses in one measured run). The debug info sessions hold every pause of spin to
  that one rule.
- **The sampler symbol and its generated layout.** A macOS executable names `rt.sigreturn` as one local `N_SECT` symbol
  of `__text`. `tools/gen/abi` writes the sample record's layout for the library (`stdlib/system/sampler/layout_gen.maxon`)
  from abi.tsv, which `runtime/profile.maxon` and the Sampler each copied by hand. The Sampler spans the program's
  `rt.sigreturn` (`_sigtramp` for a process that names none), and `__prof_mach_sample` reads the ucontext across the whole
  trampoline, so a sample there is charged to the code the signal interrupted.
- **The codesign layout.** A macOS executable's signature ends `__LINKEDIT` and the file: only `__LINKEDIT`'s memory size
  is whole pages. codesign refuses to remove or replace a signature otherwise, which the attachable copy needs.
- **Lines of code the passes after selection add.** An edge's block and a preheader take the span of the branch that
  enters them, and a block that nothing falls into opens a row of its own first line, so a stop in a back edge's moves
  reports the loop, not the line laid out before it.

## 4. Blast radius

- `maxon-bin/debugger/`: isa, registers, host, host_macos, host_windows, engine, symbols, threads, values, session.
- `maxon-bin/backend/`: entry, entry_arm64, entry_macos, linker, codesign, macho, routine_asm, green_arm64, interrupt,
  isel, testing.
- `maxon-bin/driver/`: debug and dap.
- `runtime/`: macos_debuggee and profile.
- `stdlib/system/debuggee/`.
- `tools/gate/suites/debuginfo.maxon` and `tests/servers/` (harness, mcp, dap).

## 5. Obligations

- The libSystem import rows needed a seed before any code that called them, so they landed as rows, then a pin, then use.
- The docs:
  - CLI_REFERENCE's debug rows, symbolize form and refusal;
  - COMPILER's "Debug info";
  - LANGUAGE_REFERENCE, SUBSET and DIFFERENCES on the fault line;
  - QUICK_REFERENCE;
  - the website's debugging page;
  - runtime/README and STDLIB_REFERENCE for the Mach surface.

## 6. Acceptance

The following run on arm64 macOS:
- every session check of the debuginfo suite;
- every MCP debug case;
- every DAP case in `tests/servers`;
- the fault-line check of every target, which symbolizes `rip` against `diag_base`.

## 7. Staging

Several landings in this order: the seam (S), the import rows (A1), the seed pin, the runtime and stdlib Mach surface (B),
and the host with its tests and docs (C).

## 8. Open questions

None.

## 9. Amendments

- 2026-12-12: the exception claim became `__ManagedExceptionClaim` (ruling 221-b).
- 2026-12-13: the fault line gained `diag_base` (ruling 221-fault).
  - Through the landing:
    - a walk on macOS that stood in libSystem was empty;
    - every hand-written arm64 frame ended a walk.
  - Both were fixed in the landing.
- 2026-12-13: the runtime's own trampoline and the signal-frame walk, the stopper-written slot (question 221-c7, option
  A), the sampler symbol (ruling 221-c6-sampler, option A), the scheduler answer (ruling 221-c6-sched) and the codesign
  layout joined the landing.
- 2026-12-25 (#991): a debug session makes one wait on every source it has, in place of repeated looks.
  - On Windows it waits on its thread's debug object, tied to the completion port by a wait completion packet; there is no service and no second thread. `DebugPort.nextEvent` looks first and only then gives an arrival to park.
  - Every pause that the host took is answered by `paused` or by `exited`, by one alone and never by a bound.
  - A killed session's program ends with it, by the runtime's kill-on-close job (code 0) or by the close of its debug object (0xC0000354), whichever the system closes first. What the program detached is ended by the job alone. Both guards stay: with the system's kill off, a program let go would run on with the debugger's breakpoints in it.
  - `maxon dap` sends output at once after a quiet time, then at most once in 10 ms or 64 KiB, and before any stop, exit or answer.
