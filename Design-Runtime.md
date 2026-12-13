STATUS: APPROVED

# Design: the runtime follows Go's

Maxon's runtime copies Go's runtime design. A mechanism that differs from Go's has a reason that still binds, written beside it. Otherwise the difference is a defect.

## The rule

A runtime change names the Go mechanism it copies. A change to how `runtime/` locks, waits, wakes, schedules, polls, keeps time, starts or waits for a process, handles a signal, preempts or allocates names the Go file and function it copies, in its commit message (`lock_spinbit.go` `lock2`) and in the function's comment ("Go's lock2"). Where it differs from Go, the comment states the reason that still binds: the ownership model, a target, or no collector. The reviewer reads that Go function beside the change, and refuses a change that names neither. The rule is in `maxon-bin/AGENTS.md`.

## Waiting and locks (#678, part 1)

The runtime copies Go's `lock_spinbit.go` and its per-M semaphore.

**One sleep per thread context**, `semasleep` / `semawakeup`. It counts, so a wake that comes first is kept.
- Linux: a futex on a count word.
- Windows: an auto-reset event.
- macOS: a pthread mutex, cond and count.

**Locks** are `lock2` / `unlock2`:
- four spin rounds and one `osyield`;
- then the waiter pushes itself on a waiter stack and sleeps;
- a sleeping bit tells unlock when to wake, so an unlock with no sleeper makes no system call.

**Every other wait on another thread's word is a `note`.** The waiter publishes its context, and the party that completes the wait wakes it.

**Refused:**
- an address wait (`WaitOnAddress`, `os_sync_wait_on_address`, `__ulock`): Go uses none of them, the macOS call needs 14.4 against a floor of 13.0, and `__ulock` is private;
- yielding in a loop.

## The audit (2026-12-13)

**Defects:**
- **#678 part 1:** locks and one-word waits spin and yield.
- **#678 part 2:** a readied list from the event queue goes to one processor (Go's `injectglist`).
- **#678 part 3:** the monitor wakes every 10 ms while the program is idle (Go's `sysmonwait`).
- **#678 part 4:** pooled stacks on Linux and macOS keep their pages (Go's `gfput` / `stackfree`).
- **#678 part 5:** a green thread held by the debugger is polled, not parked.
- **#671:** an exit waiter that is never woken, and pipes still held after the end.

**Justified differences:**

| Mechanism | Go | Maxon | Why it differs |
|---|---|---|---|
| Timer steal | last round only | every search | its reason is in the code's comment |
| Windows sockets | overlapped I/O | AFD poll | one edge-readiness model on every system |
| Waiting for a child | a thread blocks in `wait4` | pidfd, `EVFILT_PROC` or a wait packet in the event queue | no thread per wait |
| macOS spawn | fork under a lock | `posix_spawn` with close-on-exec by default | closes the inheritance race |
| Process trees and jobs | none | a Maxon feature | |
| Preemption | asynchronous plus a prologue check | asynchronous only | stacks are fixed |
| Heap cache | per processor | per thread, returned when the thread is idle | frees come from any thread and there is no collector |
| Scavenger | paced to a GC goal | the monitor's tick, down to a tenth of in-use | there is no GC goal |
| Stacks | copying | a fixed reserve with a guard page | a borrow is an address in a frame |

**Faithful:**
- the thread park;
- the green mutex;
- the runnext backoff;
- timers;
- Windows handle inheritance;
- the signal stack and the macOS signal wake.
