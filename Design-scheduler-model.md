STATUS: approved 2026-12-19; T1 landed at ddfe7855. Issue: [#774](https://github.com/maxon-lang/maxon/issues/774), whose plan comment is the full ruling.

# The scheduler's model

The interpreter's second mode, `maxon interp --model=x64-linux`, runs the runtime's real code: the scheduler, green threads, timers, the monitor, the event queue, the allocators and start-up. No runtime function is replaced or stubbed. They are lowered for `x64-linux` to the IR the native build lowers, and run on a model of the machine beneath. The `fuzz --scheduler` lane searches seeded schedules for scheduler defects. It lives in `maxon-bin/model/`, beside the interpreter, and shares its compile, IR visitor, seeded generator, oracle set and fuzz judge. A shared part is moved where both can use it, never copied.

## One source of meaning

Every IR operation, runtime entry, backend routine and system call gets its meaning from the tables the backend reads. The model has no layout of its own. Anything without a meaning ends the run as a model gap that names what it met and the function it was in. Gaps are counted apart from findings.

## The machine beneath (Linux host)

- **Memory:** raw, sparse, with pages made on first touch. Unmapped and guard pages fault.
- **Start:** the loader and start-up as the kernel lays them out.
- **Threads:** model OS threads. `rt.threadStart` and the stack switch are intrinsics over the runtime's own switch records, with synthetic stack pointers inside the recorded stack bounds.
- **Atomics:** each atomic operation is one indivisible step.
- **futex:** wait and wake, with the kernel's check-and-enqueue. Spurious returns are a seeded choice.
- **The event queue:** epoll with its eventfd break. Early returns are a seeded choice.
- **The clock:** a fixed tick per visible step, with seeded jumps of 1 µs to 20 ms. When every thread is blocked, it moves to the earliest OS deadline, the rule of Go's `testing/synctest`.
- **Signals:** delivered as a scheduler choice, with a signal context the runtime reads, including asynchronous preemption.

## Memory ordering

The model is sequentially consistent, plus a happens-before race detector over raw memory (`rawRace`, FastTrack epochs). The fix for a race is an acquire or release access. x64's store-then-load reordering is deferred to per-thread store buffers, the first follow-up.

## Search

- **When threads switch:** only at synchronisation steps (acquire, release, read-modify-write, futex, epoll, yield, spin pause) and at system calls, stack switches and thread starts.
- **Strategy, drawn per seed:** PCT (d ∈ {1,2,3}) or random preemption.
- **Fairness:** a spin pause or yield drops a thread to the lowest priority.
- **Swarm:** each seed draws a harness, a processor count, a strategy and half the knobs.

## Oracles

Whenever every model thread is blocked in the OS, read-only probes of the runtime's own functions run, and a store during a probe fails the run.

| Oracle | It fails a run when |
|---|---|
| `timerOwed` | the earliest timer is due at T, and no blocked thread has a deadline at or before max(T, now) plus the host's wait granularity (1 ms on Linux) |
| `readyOwed` | a run-queue entry is on the global queue, or on an idle processor's ring or runnext, before the drain is decided |
| `hang` | every thread is blocked with no deadline anywhere |
| `runTwice` | a frame stack is made active twice, or a behaviour starts twice |

A run also fails on a runtime panic, a machine fault, the step limit, output different from expected, or an unexpected exit 2. A failure prints the runtime's dump, each thread's frames, and the replay command.

## Harnesses and CI

- **Harnesses:** `tests/runtime/model/`, which run natively too, with no test holds. They cover park and ready, timers, the event queue and the blocking-call hand-off, plus three existing scheduler tests. A directive marks a harness; it is refused outside `tests/runtime`.
- **The gate:** a "fuzz scheduler" step of 200 seeds, never below 50 if the cost overruns, focused on changes to `runtime/`, `maxon-bin/model/` or a harness.
- **Nightly:** 20,000 seeds.

## The test-hold rule

After the oracle lands (T3), a fix of a lost wakeup proves itself with a model harness and a seed, and the scheduler's test-hold word gets no new bits. The existing holds and their tests stay.

## Tasks

| Task | What it delivers |
|---|---|
| T1 | the executor for single-threaded runtime programs |
| T2 | threads, the stack switch, futex, epoll, the clock, signals and the search |
| T3 | the oracles, harnesses and the lane in the gate and nightly; its proof is that each of four historic lost-wakeup fixes, planted back, is found within 2,000 seeds |
| T4 | the raw-memory race detector; its first real finding is `schedNeedSpinningOffset`'s plain accesses |

## Rulings made in T1

- **What the model runs:** the lowered lists after the optimizer, the ones the emitter gets, never the interpreter's lists from before it.
- **Functions and what is scheduled come from the linker.** The in-process link exposes its symbols, section sources, segments and scheduled set; there is no second reach computed over the IR.
- **The loader maps the linked ELF's segments.** The interpreter's program is not shared with the model; the compile is.
- **One source of meaning for routines:** the backend's routine vocabulary also records a stream of routine operations that the model executes. Each operation that instruction selection lowers to a call has one backend lowering function, used by both. Raw assembly outside the vocabulary (the entry stub, the stack wipe, the vector register store) is a model intrinsic that reads the emitter's named constants. Refused: interpreting machine code, and a hand-written meaning per shape.
- **Model gaps in the corpus:** a `tests/runtime` program the model cannot run yet carries `// model-gap: <kind>`, where the kind is `signals`, `files`, `processes` or `residue` (a program that reads register or stack residue the model has no machine state for). A stale directive fails, and so does a gap without one. Such a program's output must be a prefix of its expectation, and all of it for `signals`.
- **The start:** the Linux layout of the initial stack and auxiliary vector, a deterministic clock, and a fixed list of system calls in T1. `--model` takes only `x64-linux`.
- **The model compiles its own x64-linux build** for the corpus, since a native build may come back from the build cache without lowered code.

Later work named by T1: port the x64 and arm64 Linux entry stubs to the routine vocabulary, which retires the stub intrinsic; file and process system calls under the model.

## Deferred

1. Per-thread store buffers.
2. The Windows host model.
3. The macOS host model.
4. Exhaustive bounded search.
5. Ordinary programs with services under the model.
6. Lock ranking.
