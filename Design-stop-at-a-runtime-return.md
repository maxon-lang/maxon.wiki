# A request to stop that lands in the runtime is taken as the runtime returns to the program

STATUS: APPROVED 2026-12-23
REV:    1
BASE:   0d02b37d, tree clean, 2026-12-23

Issue: [#928](https://github.com/maxon-lang/maxon/issues/928). Paths are from the repository's root. "Program code" is the code the link marks preemptible: the program's and the library's. An "entry" is a call from program code into code that is not (the runtime, a drop or copy routine, a hand-written stub).

## 1. The problem

Two green threads on one processor (`MAXON_MAX_PROCS=1`). One loops over `text.contains(…)` on a 64 KB text, or over a compare or `hash()` of 1 MB. The other is ready.

- **Expected:** the second waits at most the time slice (10 ms) and one entry of the runtime.
- **Actual:** no bound. The monitor's request lands in the runtime, where nothing is stopped, and nothing takes it when the entry returns. The monitor asks again every 0.1 to 1 ms, and each ask must happen to land between two calls. On x64 Linux, 97 to 112 of about 120 runs of the three longest rows passed 1 s.

Two more effects of the same cause:

- `tests/runtime/a-quit-signal-dumps-the-runtime-state-while-every-processor-runs.maxon` hangs now and then: its spinners loop over `greenArgument`, a function of the runtime, on every processor, and `main` waits for a processor before it can send the signal.
- A dump on Windows says "running on another thread, its stack unavailable" for a green thread that runs in the runtime.

**What proves it fixed:** each row of the issue's table ends by structure; the scheduler model's lane finds the loss with the change undone; the dump lists the calls.

## 2a. Source facts

### Delivery
- `stopFinding` (`runtime/green.maxon:1283-1300`) refuses a stop in this order: not the asked green thread, no ask, in a bracketed call, a runtime lock or a test's hold, stack room under 2048 bytes, and last an instruction outside the table of preemptible code.
- POSIX: `preemptSignal` (`runtime/monitor.maxon:636-653`) runs on the stopped thread, on its signal stack. Windows: the monitor suspends the thread, reads its registers and writes them (`:455-500`). It asks for `CONTEXT_CONTROL` only (`maxon-bin/backend/abi.tsv:401`), which on x64 holds rip and rsp but **not rbp**.
- `resumeAt` (`runtime/green.maxon:1354`) writes the stopped address in the word below the stack pointer and sends the thread to `rt.asyncPreempt`. On Windows it lowers the stack pointer to that word first, since the kernel may lay the frame of a special user APC there.
- `rt.asyncPreempt` saves every register but the reserved arm64 scratch x15 and x18 (`maxon-bin/backend/green.maxon:290-325`, `green_arm64.maxon:251-303`), so a stop may be at any instruction of program code. Its return word is **not** the return of a call: the registers under it are live.
- An ask that was not taken where it landed is looked at only by `honourAsk` (`runtime/green.maxon:1264`): a park's return, a bracketed call's end, a clock's read, a message's start.

### The return address
- x64: a function with a frame starts `push rbp; mov rbp, rsp` and ends `leave; ret`, its return at `[rbp+8]` (`encode_x64.maxon:259-283`, `:313-324`). A leaf without a frame pushes only the callee-saved registers it uses, first, and pops them right before `ret`. Any call, spill, push or pop gives a function a frame (`:330-376`).
- arm64: a function with a frame stores x29 and x30 as a pair, then sets x29; its epilogue loads both back in one instruction (`encode_arm64.maxon:421-446`, `:470-480`). A leaf without a frame has no prologue and no saved register, and any instruction that names x30 gives a function a frame (`:305-313`), so its return is in x30 throughout.
- rbp, x29 and x30 are reserved: no value is allocated to them (`targets.tsv:53`, `:75`).
- **So the chain of frame records from the frame pointer is true at every instruction of the image's own code but its intrinsic stubs.** In a leaf, in a prologue before the frame pointer is set and in an epilogue after it is restored, the frame pointer is still the caller's. The chain then leaves out one return, and never gives a word that is not a return.
- Hand-written routines that call something make a record (`routine_asm.maxon:478-505`, `:453-476`). Routines that jump on (`jumpSymbol`, `tailSymbol`) have given their frame back first (`routines.maxon:1205-1210`), or made none. `rt.copyBytes` and the routines of `beginLeafRoutine` push nothing (`start.maxon:136-149`, `:185-191`).
- Intrinsic stubs break the rule: `rt.asyncPreempt`'s return word; `rt.stackSwitch`; `rt.stackWipe`, which takes its return address off the stack (`green.maxon:191-259`); Windows' `rt.fault`, called by the system with any rbp (`entry.maxon:754-792`).
- In a DLL's or libSystem's code rbp may hold anything, but each call of an import writes the thread's system record first: pc, stack pointer and frame pointer of the runtime's own frame, its pc stored last and cleared first (`isel.maxon:1305-1337`, `entry.maxon:360-388`). Linux makes system calls directly, and a signal lands after the call, in the runtime.
- The image says nothing of which function has a frame. `CodeSection` holds `preemptible` and the stack it takes (`unit.maxon:350-377`), and the frame descriptions go into the sidecar alone.
- Measured on a small service program of 851 functions: 69 functions of the runtime are leaves without a frame, `bytesEqual`, `fillBytes`, `bytesAreSimple` and `zeroRange` among them. A program may call such a leaf directly, and it may run over megabytes.
- Calls do not switch stacks, compiled code tail-calls nothing, and nothing unwinds past a frame without returning through it: errors are returned values, a cancel is cooperative, and a panic ends the process. A finished green thread leaves by `greenMain` (`runtime/green.maxon:894-907`), which the program's code has returned to by then.
- Every internal call loses the same registers (`machine.maxon:520-527`): there are no per-callee sets.

### Readers of return addresses
- In process: `nextFrameRecord`'s callers `traceFrames`, `runningFrames` (heap profile, sanitizer) and `traceLikely`; `failingStart`; `dumpGreenStack` (`runtime/trace.maxon:170-318`, `:456-485`; `runtime/dump.maxon:410-431`).
- Out of process: `FrameWalk` (`maxon-bin/debugger/walk.maxon:203-460`, `isa.maxon:55-440`), used by the debugger, the debug adapter, the MCP tools and the profiler's sampler, which reads a held thread's stack through `HeldMemory` (`profile_memory.maxon:84-125`). `walkedTo` (`engine.maxon:1376-1407`) lets the program **run freely** when a step returns to code that is not the program's.

### The model
- It runs the runtime's real code as x64 Linux IR and models the hand-written stubs (`maxon-bin/model/handlers.maxon`). A signal lands between any two IR operations, the runtime's too. Return words are in the model's memory, and `returnFrom` goes where the word says (`machine.maxon:374-377`).
- Every IR function there pushes a frame record, the leaves too (`machine.maxon:616-647`), and a stopped function's address is its entry plus 2 (`threads.maxon:20`).
- No oracle judges by the clock.

### Go, and one runtime that does this
- Go's request also poisons the stack guard, so the next prologue takes a signal that landed badly (`runtime/preempt.go`, `isAsyncSafePoint`; `runtime/proc.go`, `preemptone`). Maxon's stacks have no prologue check, so nothing here stands for that half. Go has the same gap for a loop that calls only assembly.
- The .NET runtime changes a return address for exactly this reason (`src/coreclr/vm/threadsuspend.cpp`, "Redirection vs. Hijacking": "Returning from a managed method is *always* a safe point"). It treats a processor's shadow stack apart, where a changed return address faults. It also warns that the registers read of a suspended Windows thread are not always accurate.

## 2b. Spec-surface facts

- `specs/sched-preempt.md` owns the behaviour. Its rule for cases: no clock and no amount of work bounds a spinner; `main` releases it only after the bystander has answered, so starvation is a time-out. Its documentation says a `spawn` is no point of preemption, and that the ask goes through a stack guard check, which is already false.
- `tests/runtime/green-preempt-runtime.maxon` covers short entries only (clock reads, an allocation).
- `tests/runtime/stack-switch.maxon` pins that the test's code is preemptible and `alloc` is not.
- The words "running on another thread, its stack unavailable" are pinned by `tests/runtime/a-running-green-thread-readied-meanwhile-is-listed-as-running.maxon`, `maxon-bin/driver/tracetext.maxon` with its tests, and `docs/CLI_REFERENCE.md`.
- The two tests of the quit signal do not run on Windows, which has no such signal.
- `Design-scheduler-model` rules that a fix of a lost wake proves itself by a model harness and a seed, with no new test-hold bits.

## 3. The approach

**When a request lands where a stop is not legal, the stopping code changes the nearest return address into program code, so that the entry returns to a new stub, `rt.returnPreempt`. There the thread stands exactly where a stop at the return address would find it, and stops if the request still stands.** It costs nothing unless a request is made.

### 3.1 One map of the code
The table of preemptible code becomes a **map of the code**: sorted rows of a start and a kind, one search for every question. Neighbours of one kind are one row, except leaves that push. The kinds:

| Kind | Which code | Where the return is |
|---|---|---|
| program | what is preemptible today | a stop is legal here |
| framed | compiled non-program code with a frame, and every routine not named below | the chain of records |
| leaf, with its pushes and prologue length | compiled non-program code without a frame; `rt.copyBytes`; the routines of `beginLeafRoutine` | x64: above the pushes; arm64: x30 |
| opaque | every intrinsic stub | nowhere: nothing is armed |

The encoder knows the kind as it writes the function (`lay.framed`, `savedRegs`). `CodeSection` keeps it, the unit's file in the build cache keeps it, and the check that two definitions of a symbol are one thing compares it. For the measured program the map is 145 rows, about 1.2 KB; today's table is under 150 bytes there. `preemptibleAt` becomes a question to the map.

### 3.2 Finding the slot
From pc, sp, fp (and x30) of the stopped code:

1. **pc in the image's code.** Opaque: nothing is armed. At a `ret` (read from the code): x64 `[sp]`, arm64 x30. In a leaf past its pushes and not at a pop: x64 `[sp + 8 × pushes]`, arm64 x30. If that return is program code, it is the slot. If not, go on with the chain from fp.
2. **Anywhere else in the image's code**, the chain from fp.
3. **pc outside the image** (Windows, macOS): the system record gives the runtime's frame, and the chain starts at the record's fp. With no record, nothing is armed. rbp of a DLL is never used.
4. **The chain:** the first record whose return is program code holds the slot. It ends with nothing armed at a record outside the green thread's stack, or a return that is opaque or outside the image. A return equal to the stub's address is opaque, so a slot already armed is left as it is, and a stop already under way in `rt.asyncPreempt` is never armed.

**Where it is not exact:** at the one to three instructions of a prologue or an epilogue where the frame pointer is still or again the caller's, and at a leaf's pushes and pops, the chain gives the return of the program function that made the call, one frame further out. That is a true return of a live frame, so changing it is legal; it only stops the thread later. The next ask, 0.1 to 1 ms later, finds the nearer slot and moves the change there. A word that is not certainly a return is never written.

### 3.3 Arming
- Asked where the thread runs the asked green thread, the ask is set, the thread is in no bracketed call (its end takes the ask) and pc is not program code. The stack must have `asyncPreemptStackBytes` below the stack pointer the return will have: x64 the slot's address plus 8; arm64 the record's address, which is below it, or sp for a leaf.
- **A held lock of the runtime does not matter.** Arming writes two words of the green thread's own record and one of its own stack, takes no lock and allocates nothing. Whether a stop is legal is decided again at the return.
- One change stands at a time, kept in two words of the green thread's record: the slot (or a mark for x30) and the original address. Moving it: put the original back in the old slot, write the two words, write the new slot. **The order gives one invariant for every reader: where a return address is the stub's, the two words describe it.**
- Returns nest, so an outer slot is live until it is passed. It is moved only when a nearer one appears (the runtime called back into the program, or §3.2's late slot).
- Windows: the monitor asks for `CONTEXT_INTEGER` too, to read rbp. Arming sets no register, so it needs no `SetThreadContext`, and is allowed while the system reports the thread in a system call, where only the system record is trusted. It is refused where the system reports an exception being handled, or reports nothing. The slot was written by the thread itself, above its stack pointer, so its page is committed and is no guard page. The suspension and the resumption order the writes.
- Linux and macOS: the handler runs on the thread itself, so program order is enough. The writes are release stores, so that a debugger or sampler that holds the thread sees them in order. arm64 changes x30 in the signal's saved registers.

### 3.4 The stub
`rt.returnPreempt` is reached by the entry's own `ret`. It loads the green thread from the thread's context, stores the original address in the word below the stack pointer, clears the change, and jumps to `rt.asyncPreempt`, whose entry state that is.
- **x64:** it first lowers the stack pointer over that word, so that an APC on Windows cannot overwrite it. It reads the original from the record, never from the stack, since an APC may come between the `ret` and its first instruction. It saves and restores the registers it uses, with instructions that change no flag. It raises the stack pointer again where `rt.asyncPreempt` wants it unmoved (Linux).
- **arm64:** it uses only the encoder's scratch registers, which hold nothing at a call's return, and puts the original address back in x30.
- A signal or a suspension that lands in it finds opaque code and does nothing.
- `rt.asyncPreempted` becomes `honourAsk` on the running green thread, for both ways in: it stops where the ask still stands and no lock or test holds it off, and otherwise the program goes on at once. An ask that a park or a call's end took meanwhile, or that was withdrawn, costs one pass of the stub.

### 3.5 Why the stop is legal
The thread enters `rt.asyncPreempt` with the registers, flags, stack and resume address that a stop at the instruction after the call would give it, and the link already lets it be stopped there. So it is no less legal than today's stop at that instruction: element addresses held across it, a held mutex of green threads and the exit claim are as they are today. The runtime has returned, so its locks are let go; where a test holds the count of locks up in its own code, `honourAsk` refuses. No entry hands the program a word of its OS thread to read in a later call: the system's error numbers are read inside the call that failed.

### 3.6 The life of a change
- It moves with the green thread, whose record and stack hold both parts, to any OS thread.
- It cannot outlive the stack: `greenMain` runs only after every program frame has returned. `finished` checks that no change stands and is a fatal error otherwise.
- A panic, a fault or an exit abandons the stack; its listing reads through the change.
- Off a green thread, in programs without the scheduler and on wasm32, nothing is armed.

### 3.7 Readers of a stack
**In process**, one function gives the return address in a slot of a green thread: the word, or where it is the stub's, the original; it reads the word again after the original, since a signal may move the change to a nearer slot between the two reads. `traceFrames`, `traceLikely` (x30 and the scanned words), `runningFrames` and `failingStart` all go through it. **Out of process**, `FrameWalk` does the same with the running green thread's record: for records, for the top frame's return, for x30, and for the return a stepped call pushed. The sampler reads the two words while it holds the thread. A thread stopped inside the stub shows the original address as its frame. A step that lands in the stub is owed to the original address, as a step diverted by a signal is owed today; without that a step out would run the program freely.

### 3.8 The dump
The freeze asks through the same request, so a green thread in the runtime now stops as its entry returns and its calls are listed, on Windows too. A thread that has not stopped after the freeze's rounds says why: ` running on another thread, in a call into the system, its stack unavailable`, or ` running on another thread, which did not stop in time, its stack unavailable`.

### 3.9 Long entries
**No entry looks at the request between its blocks.** The bound is the slice plus one entry. An entry over n bytes that takes time linear in n is short beside the slice at a megabyte, and Go does not stop inside its assembly for the same work either. An entry that would have to be cut is cut by its caller in the library, in blocks, since every return is now a place to stop; that keeps the runtime free of stops while it holds borrowed text. The decision to zero large blocks in chunks as Go does stays with [#678](https://github.com/maxon-lang/maxon/issues/678).

Text search for a needle of more than one byte is not linear: `strFindText` and `stringFindLast` (`runtime/textops.maxon:521-575`) compare at every place, so their worst case is the product of the lengths. A look inside would hide that. A task of its own makes them linear (Go's `strings.Index`); it does not hold up this change.

### Alternatives refused
- **A look at the back edge of a loop that calls the runtime:** +6% on the shortest entry, and recursion is missed.
- **A look at each entry's way out:** a short compare costs over 50% more, for every program, to serve a request that comes at most each 10 ms.
- **A check in every prologue:** every function pays, and a loop that calls only the runtime is missed. Go keeps this gap.
- **Frames in every leaf of the runtime:** it needs no leaf rows, but the shortest entries pay on every call.
- **Scanning the stack for a likely return:** a saved register may hold a code address, and writing over it corrupts the program.
- **Stopping inside the runtime at chosen places:** each entry would need its own proof about locks and the thread's words.

## 4. Blast radius

| Part | Files | After |
|---|---|---|
| A. Map and stub | `maxon-bin/backend/`: `abi.tsv`, `unit`, `unitfile`, `isel`, `routine_asm`, `start`, `linker`, `linked`, `samebody`, `green`, `green_arm64`, `entry`, `entry_arm64`, `sidecar`, `wasm_link`, with their tests; `maxon-bin/target/frames.maxon`; `maxon-bin/ir/runtime_entries.tsv`, `raw.maxon`; `maxon-bin/mxdbg/` figures; every generated file | none |
| B. Runtime and dump | `runtime/green.maxon`, `monitor.maxon`, `trace.maxon`, `dump.maxon`, `linux_green.maxon`, `macos_green.maxon`, `sched.maxon` (the counts); `tests/runtime/` but `model/`; `maxon-bin/driver/tracetext.maxon`, `panictrace.maxtest`, `tracenames.maxtest`; `tools/gate/suites/memcheck.maxon` | A |
| C. Debugger and sampler | `maxon-bin/debugger/`: `walk`, `isa`, `engine`, `threads`, `profile_run`, `profile_memory`, with their tests; `tools/gate/suites/debuginfo.maxon` | A's rows |
| D. Model | `maxon-bin/model/`; `maxon-bin/interp/oracles.maxon`; `maxon-bin/driver/fuzzscheduler.maxon`; `tests/runtime/model/` | A's rows to write; B to turn green |
| E. Documents and spec | `docs/COMPILER.md`, `LANGUAGE_REFERENCE.md`, `DIFFERENCES.md`, `CLI_REFERENCE.md`, `docs/internals/debugger.md`, `docs/internals/cown-runtime.md`, `runtime/README.md`, `specs/sched-preempt.md`, and the generated site pages | B |

The files are disjoint. B, C and D can be written side by side once A's rows and generated files are there.

**What the model needs (part D):**
1. `rt.returnPreempt` in `handlers.maxon`, step by step as the native code.
2. A leaf of the map runs with no frame record and with its pushes on the stack, so that the runtime's finder reads what it reads natively. A stopped function's address is the first past its prologue, and at least entry plus 2.
3. One oracle, `stopOwed`. The machine marks a green thread when a preemption signal's handler has returned into code of its that is not program code, with the ask set, no bracketed call, room for a stop, and a program frame below it with no `rt.asyncPreempt` between. The mark goes when the ask is taken or the green thread leaves its stack. A return into that program frame with the mark there, no lock and no test hold is the finding. It reads state only, never the clock. `Design-scheduler-model` gains the row, and still does not judge the monitor's 10 ms.
4. Two harnesses: on one processor, a loop over a long compare beside a ready green thread that ends it; and a chunk of a parallel loop that calls long entries while its caller's return is already changed, so that a change is moved outward to inward.

## 5. Obligations

- x64 Windows, x64 Linux, arm64 Linux and arm64 macOS each have their arm; wasm32 has none and arms nothing.
- The commit message and the comments name Go's `runtime/preempt.go` `isAsyncSafePoint`, `runtime/proc.go` `preemptone` and `runtime/os_windows.go` `preemptM`, and why this differs: no prologue checks the request here.
- `abi.tsv` rows for the two words of the green record, the kinds of the map and one count, `armed`, in the counts of `MAXON_COUNT_PREEMPTS`; then `gate generate`. The unit file's format changes, so its version does.
- `requireAsyncPreemptRoom` measures the new path; the bound of 2048 bytes is raised only if the link says so.
- The image must never be marked for a processor's shadow stack (Windows' CET flag, Linux' property note) or arm64 return signing while this stands. None is today; the comment on the PE flags says so.
- No new seed: nothing in `maxon-bin/`, the gate or the generators uses the new entry. No release note: no released program compiles or runs differently.
- Sentences to correct: "runtime code is never stopped" stays true; "nothing takes it later", "within a few slices" and "a spawn is not a point where a green thread is preempted" do not. The stale words on the stack guard in `specs/sched-preempt.md` go too.

## 6. Acceptance

| Part | Test | Assertion | Why red today |
|---|---|---|---|
| A | `maxon-bin/backend/start.maxtest`, `samebody.maxtest`, a new `codemap.maxtest` | each kind has its row (a leaf with no push, with one of each width, a framed function, `rt.copyBytes`, a stub); the map of a linked image agrees with the code bytes of every function on x64 and arm64; two definitions of different kinds are refused; the stub changes no flag and no register | no such map or stub |
| B | `tests/runtime/an-ask-in-a-long-entry-is-taken-as-the-entry-returns`, on one processor | for each row (compare 1 KB, 64 KB, 1 MB; hash 1 MB; contains 64 KB; map lookup; copy and fill of 1 MB), a spinner that only the bystander's answer releases ends, and the bystander ran after at most a few asks, by the counts | the bystander never runs, or after hundreds of asks |
| B | `tests/runtime/a-return-that-stops-keeps-every-result` | a word, a String's two words, a float, a thrown error and every callee-saved register survive a stop at a return; repeated under `--fast-preemption` | no stop lands at a return |
| B | `tests/runtime/a-nearer-return-takes-the-ask-over` | runtime, program and runtime again on one stack: both returns reach their callers | as above |
| B | `tests/runtime/a-walk-through-a-changed-return-names-the-caller` | a panic, the heap profile's walk and a dump name the original caller | the stub does not exist |
| B | `tests/runtime/a-dump-lists-the-calls-of-a-green-thread-in-the-runtime`, on Windows through the dump's event too | its calls are listed; a thread in a long system call says so | "stack unavailable" for both |
| B | the quit-signal test, repeated 500 times | no hang | now and then, by §1 |
| B | the memcheck step | no error, and its counts show stops at returns | the count does not exist |
| C | `walk.maxtest`, `isa.maxtest`, `engine.maxtest`, `threads.maxtest`, `profile_run.maxtest` | a walk through a changed slot and a changed x30, at each instruction of the stub, and between the writes of a move; a step over and a step out through the stub end at the caller | the walk ends or names the stub; the step runs on |
| C | the gate's `debug info` step | finish out of a long entry of a preempted program stops in its caller | as above |
| D | the two harnesses; `handlers`, `threads` and `probe` tests | 2,000 seeds find nothing. In a scratch tree, each of these undone alone is found within 2,000 seeds with a replay line: arming at all; the leaf rows; the put-back of an outer slot | `stopOwed` finds the runtime of today |
| E | `specs/sched-preempt.md`: `a-loop-over-a-long-text-yields-to-a-bystander` and one over `contains`, `procs: 1` | the bystander answers, then releases the spinner | times out |

The issue's table is measured again on x64 Linux and one arm64 host and goes in the commit message: no row passes the slice plus one entry, plus the ask's gap of 1 ms and the time the system takes to run the thread. The shortest entry is timed before and after and must not move.

## 7. Staging

ONE landing. The map without the stub has no reader, the stub without the readers breaks traces and steps, and the model must hold the runtime that lands.

A separate task, with no order between the two: text search for a longer needle takes linear time (`runtime/textops.maxon`).

## 8. Open questions

Approval is asked for:
1. The approach: the runtime changes a return address on a green thread's stack. Go does not do this.
2. The bound: the slice plus one entry, with no look inside long entries.
3. The oracle `stopOwed`, an addition to the approved design of the scheduler's model.

Assumed, not read in this tree, and to be shown by the first red run: rbp is in `CONTEXT_INTEGER` and not in `CONTEXT_CONTROL` (Windows' headers); a suspended thread that the system reports in a system call runs no code of its own until it is resumed.

## 9. Amendments

2026-12-23: `stopOwed` also reports how often it judged. The table of the issue is measured again on x64 Linux only.

