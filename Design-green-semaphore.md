# A green thread waits on a semaphore of the runtime
STATUS: LANDED c36703a2, 2026-12-23
REV:    1
BASE:   0c74c27, tree clean, 2026-12-23 (read against Go 1.27.5)

Part 13 of [#678](https://github.com/maxon-lang/maxon/issues/678), with the mutex items of part 14: see [[Design-Runtime-Audit]].

**1. What still waits by a yield or a poll on main** (processor time of the waiter over a 200 ms hold, x64 Linux; an idle control costs under 1 ms)

| place | cost | becomes |
|---|---|---|
| `eventForget` (eventqueue:150) | 200 ms, 0.6 M yields | count that releases at zero |
| `awaitNoUsers` (spawn:544) | 200 ms, 0.6 M yields | count that releases at zero |
| `hubMade` (interrupts:161) | 200 ms, 0.6 M yields | once, under a hub mutex |
| `osInterruptWatch`, hub ending (interrupts:215) | 200 ms, 0.7 M yields | the same mutex, held by the last cancel until the hub's thread has ended |
| `endClaim` (subprocess:846) | 18 ms, 360 thread wakes | mutex beside the state; `endHeld` goes |
| `startsAwaited` (Process:333), `treeClaimed` (Process:5518, Windows) | the same 1 ms poll, not measured | timed acquire |
| `treeAwaited`, Linux (subprocess:2752) | 18 ms; 72 ms with 50 grandchildren | parks on the reaper's relay: a new request, answered once the reaper is childless |
| `memberEnded` (Process:2222), `askedForDump` (subprocess:986) | `askedForDump` 17 ms; `memberEnded` not measured alone | parks on the exit event with the deadline, then looks, as `rootParked` does today |

The audit's other places are already fixed (streaming, settle and look are mutexes, `endWaits` is a reference count, the Windows tree waits on member handles).

**2. The table** (Go's `semtable`): 251 roots, 128 bytes apart, one kept block (32 KB) made with the scheduler.
- **Key and lock:** the word's address; a `lock2` per root, taken last, with the waiter readied after it is released.
- **Entry:** in the waiter's green record, which is never freed. While queued it belongs to the root; whoever unlinks it under the root's lock owns the one wake. A waiter that finds itself unlinked still parks to take its permit.
- **Release:** hands the unit to the first waiter, or adds it to the word, all under the root's lock, and touches the record no more. Go adds first and reads `nwait` without the lock; its collector keeps the record alive, and ours may be freed as soon as the unit can be taken.
- **Counts:** the closing bit is in the same word as the count, exactly one drop releases, and the closer always acquires (`fd_mutex.go`, `FD.Close`).
- **Deadline:** a timer unlinks the entry under the root's lock, or finds it gone and does nothing.
- **Cancel:** leaves the waiter queued, as today and as in Go. None of these waits may end at a cancel: each needs the lock, or frees what it waited for. The model case shows that a cancel racing the release neither ends the wait, nor loses the wake, nor leaves a permit.
- **Thread without a processor** (the exit gate): the entry is in its thread context, marked, and it sleeps on its own semaphore (part 1). A releaser without a processor readies through `injectGreenList`.

**3. Mutex:** its queue, tail, count and lock leave the record for the table. Its two part 14 items go in: a `goyield` after the starvation handoff (new: own queue's tail, strand kept) and `canSpin`'s test for one processor. Baseline: 17.9 ns per uncontended pair (16.3 to 19.8), 16.5 M ops/s with 4 contenders. The uncontended path does not change.

**4. Polls that stay**, no kernel event: `confirmStopped` (the stop of a process that is no child), `hostHeldGroupsLive` and `treeEnded` on macOS (a process group), the Windows relist pause (`ACTIVE_PROCESS_ZERO` is not promised; the audit's fix rested on it), the last looks after a macOS exit event (it precedes the zombie), the profiler's ptrace waits. `runLogStop`'s `osyield` stays: it is Go's `traceAdvance`.

**5. Refused:** a queue per record (today's; a release touches a record that may be freed); a pool of entries; Go's retry after a wake (a direct grant keeps one wake per wait); Go's treap (a list of distinct addresses per root with a chain each; few distinct addresses wait at once); a cancellable acquire with no user.

**6. Files:** `mutex`, new `sema`, `sched`, `green`, `timers`, `eventqueue`, `spawn`, `interrupts`, `subprocess`, `linux_subprocess`, `linux_reaper`, `Process`, `waitchain` (all `runtime/`), `abi.tsv`, `fuzzscheduler.maxon` (harness row), `runtime/README.md`, `docs/COMPILER.md`.

**7. Acceptance, red today:** for `eventForget`, `awaitNoUsers`, the hub, `endClaim` and `treeAwaited`, a held waiter makes 0 yields and almost no thread wakes (today 0.6 M yields, or 360 wakes). A mutex hand-off with `MAXON_MAX_PROCS=1` runs the starving waiter before the unlocker goes on. New, so with no red: a model harness for acquire, release, deadline and cancel, over 200 seeds in the lane, shown to fail with the check under the root's lock undone. The model runs no processes, so the child and tree clients are covered by native cases. Mutex timed again against the baseline.

The model case for the release lets the waiter end and its record be taken again within the case, since that is where a use after free would hide. The mutex stays within the noise of the baseline without contention, and is no worse with 4 contenders.

**8. Staging:** one landing.
