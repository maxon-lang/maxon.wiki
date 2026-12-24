# A thread ends with the green thread pinned to it, and a context names the green thread that runs
STATUS: APPROVED 2026-12-24
REV:    1
BASE:   5a9f61b867, tree clean, 2026-12-24 (read against Go 1.27.5; nothing built or run)

What still stands of parts 14 and 15 of [#678](https://github.com/maxon-lang/maxon/issues/678) ([[Design-Runtime-Audit]]), `pollNext`'s wait made a note, and the order of `execute`.

**1. What stands** (`runtime/`)

| Place | Today | Consequence |
|---|---|---|
| `finished`, `unpinGreen` (green:790, 887) | a thread whose green thread finishes pinned runs others | the next green thread there inherits what the program did to the thread (user, namespace, signal mask), every time |
| `newThread` (sched:2344) | made from a pinned thread too; no limit; no retry on `EAGAIN` | on Linux the new thread copies the pinned one's state; threads grow until the system refuses |
| `semasleep`, `semawakeup` on Windows (sched:1946, 1968), futex wake (linux:912) | a failure is dropped | a false wake, or a sleeper that hangs |
| `execute` (green:590 to 600) | the status says running before the context's word names the green thread, and after it is cleared | a dump says that it runs on another thread that did not stop |
| `readiedQueued` (sched:903) | after a wait in the event queue the first readied goes to the ring's tail | A B C D runs as B C D A |
| `findRunnable`, `eventsToTake` (sched:392, 421) | spinning is not restored after an empty wait; no `pollingNet` | a late steal; contention |
| `stealWork` (sched:817) | a random start, then in order | uneven load |
| `pollNext` (windows_poll:408) | yields, then sleeps in laps, for a thread that holds the poll | against part 1's rule |

Done already: needspinning (61436d82, d61243f3), `injectGreenList` (0febde6a, d61243f3), goyield and `canSpin` (c36703a2), the Windows timed wait (82aa7364). No longer applies: macOS wait results, which Go drops too.

**2. The mechanism**
- **`execute`** (Go's `execute`, `park_m`, `dropg`). In: stack, the ask, the word, the status, the switch. Out, one function for every intent: the status, the word cleared, and only then any put, trace or give-back. The monitor's ask of a slice lives in the processor alone (`procPostedAskOffset`): posted first, then delivered to the green thread, read by each heir and cleared where the stop is honoured. `procSliceAskedOffset` and its copy go. The bounds that a stop reads come from the green thread's switch record, since in a park's window its stack may be unmapped by another thread.
- **The end of a thread** (`gdestroy`, `mexit`, `freem`). The processor is handed off, the heap's free slots given back, and the system's thread exits. Its context stays on the list, which is walked without a lock, marked; the next new thread takes it once it is off its stack, under a new number. Main's thread waits parked for the drain, as Go wedges m0.
- **Template thread** (`templateThread`), started at the first pin, on all three systems. **Limit** (`checkmcount`): 10000, a word of the scheduler's record, "thread exhaustion" through the fatal door; the thread is reserved under the lock (`mReserveID`). **`retryOnEAGAIN`**.
- **`pollNext`**: the waiter's context in a new word of the entry and a bit in its state; a bounded spin, then its semaphore. The holder's last exchange clears both, and it wakes the waiter's block, never the entry.
- **The search** (`findRunnable`, `randomOrder`, `pollingNet`): copied. Failed waits and wakes are fatal.

**3. Kept, with the reason to be written beside each**
- `idlepMask`, `timerpMask`: they change cost alone, and a mask is a shared line written at every idling, where the words of an idle processor are quiet.
- `takeInHand`'s laps: it waits for the system's completion, not for a thread's word, and is often the only party left to take it.

**4. Refused:** a second look in `askHolder` (the green thread may park after it, and the ask is lost); the word cleared before a park's status; parking every retired thread for good (one thread and one stack reserve leak per pinned finish); unlinking a context from the list; `entryGiveNoteOffset` for `pollNext` (another party may empty it).

**5. Pieces, each right on its own and landed on its own**

| | Piece | Files |
|---|---|---|
| 1 | `execute`'s order and the ask | green, monitor, `abi.tsv` |
| 2 | `pollNext`, failed waits and wakes | windows_poll, sched (semaphores), linux, `abi.tsv` |
| 3 | the search for work | sched (`findRunnable` to `eventsReadied`), socket (`arrivalHeld`) |
| 4 | reservation, limit, retry, template thread | sched, green (`schedPinToken`), linux, macos, posix |
| 5 | the end of a thread | sched, green, deadlock, monitor, macos, the two Linux entry stubs, `model/intrinsics.maxon`, `docs/DIFFERENCES.md`, the text of `Scheduler.pinToMachine` |

1, 2 and 3 run side by side; 4 follows 1 and 2; 5 follows 1 and 4. No new seed.

**6. Acceptance, and why each is red today**
- **`execute`**, model harness: a thread looks for a green thread whose status says running and that no context names, its processor's progress unchanged. **The ask**: a runtime test in which a green thread parks between ask and heir.
- **The end of a thread, the template**: model harness and native: pin, change the thread's nice value (`setpriority`, which a clone inherits), finish pinned, and make a thread while pinned; no other green thread sees the value.
- **The first readied**: a harness judged by the order of the output.
- **Limit**: native, the word lowered, exit 2 with "thread exhaustion".
- **`pollNext`, the Windows failures**: Windows only, so built here and run by CI: a held poll makes no laps; a closed event handle is fatal. Also a pinned green thread that starts a socket's poll and finishes, while another is still readied by it.
- **No oracle**: restored spinning and `pollingNet` are late or dear, never lost, and the model judges only instants when every thread is blocked. They land by reading against Go.
- Each harness: 2000 seeds by hand, since the landing gate does not run the lane.

**7. Cost:** the message benchmark around pieces 1 and 3, the two that touch the path of every message. A program that never pins pays one test for each thread made.

**8. Assumed, to be shown in the piece that rests on it:** Windows keeps the I/O of port-bound handles past the end of the thread that started it; macOS's `pthread_kill` answers `ESRCH` for an ended thread; the debugger follows a thread's exit on each system; the model orders the stub's last store.

