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

## The audit

Every file of the runtime, read against Go: [[Design-Runtime-Audit]]. It gives each mechanism its Go counterpart and a verdict (copies, justified, departs). Each departure is a part of #678, numbered from 6, with its fix ruled to Go's mechanism. Its section 3 is the record of the justified differences.
