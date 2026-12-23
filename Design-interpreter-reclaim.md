# The interpreter uses a freed object again, so a run's memory follows its live data
STATUS: LANDED d1509eed, 2026-12-23
REV:    1
BASE:   ef47477a, tree clean, 2026-12-23

Issue: maxon-lang/maxon#771. Paths are under `maxon-bin/interp/` unless said.

## 1. The problem

`maxon interp tests/run/memory-reuse.maxon` makes and drops one record at a time. Its peak memory is 191 MB for 50,000
iterations, 681 MB for 200,000 and 1528 MB for 500,000; a loop of arithmetic holds 38 MB. Expected: the peak follows what is
live, and a stale access is still told apart, exactly, from an access to the object that took the place.

## 2a. Source facts

- A handle is an index into the `o*` columns of `Heap`, a cell handle one into the `cell*` columns (`values.maxon:262`). No object
  handle is ever reused. Frame slots and the element places of arrays are.
- A word is a pair (n, r): r > 0 is an object, r < 0 the address of a cell, and n then holds a version and a seal.
- No handle crosses between two processes' `Vm`s, and no interpreted code runs inside an instruction.
- At the head of `runFrame`'s loop (`machine.maxon:893`), before the `post` test, no local of the interpreter holds a handle.
  Inside an instruction many do, so a sweep inside `newObject` or `newCell` is unsound.
- `Vm.frees` names every object freed (`ownership.maxon:686`) and is read only for one test's option.
- `nativeBoxes` is keyed by handle and never removed from (`exec.maxon:331`). So are the race oracle's histories of objects, and its
  points, whose key is the handle times 6 plus a kind.
- `p.inner` turns the handle of a promise into a plain number (`strands.maxon:583`), and `rt.async.complete` turns it back (`:483`).
- `SharedData.senders` and `Deliveries.sender` hold a handle times 2.
- Views of Strings are immortal, so they are never freed (`values.maxon:437`). Frame boxes and the parts of a parallel loop are new
  objects each time, and are marked ended with their words still in them.
- Boxes, closures and slot blocks need contiguous cells.
- `leaks` reports the first few in the order of the handles (`program.maxon:304`), and reports print the handle (`string#12`).
- Threads, promises, behaviours, strands, services, deliveries, timers and the race oracle's racers gain a row for each one made.

## 2b. Tests

The reports are pinned by `maxon-bin/**/*.maxtest`, by substring. No spec and no program of `tests/` pins one.
`// memory-limit:` is enforced by no run.

## 3. The approach

**A freed record is taken again only when no word names it any more.** The handle is the identity. There is no generation.

1. **The sweep** marks from every root, following the words of every cell it reaches, also of a cell inside a freed object, and an
   address marks its cell and the cell's holder. Then it reclaims each object that is freed (or is an immortal view, or an ended frame
   box or loop part) and unmarked, with its cells and contents. A live object is never reclaimed, named or not, so a leak is still
   reported. A freed object that a word still names is kept whole, so its report is the one of today.
2. **When:** at the head of `runFrame`'s loop, once what was made since the last sweep passes what the last one kept, with a floor.
   The cost is constant for each object made, and the memory is at most about twice what is live. The trigger draws from no
   generator of random numbers, moves no clock and counts no step.
3. **Reuse:** a reclaimed row goes on a free list; cells go on lists by the length of their run. Taking one resets every column.
   Reclaiming clears its race history, points and `nativeBoxes` entry.
4. **A creation number** for each object, in a column of its own, is what reports print and what orders the leaks.
5. **`p.inner` pins its promise** (Miri's exposed provenance).
6. **Finished threads, promises, messages, strands and services** are rows that the same sweep reclaims. The race oracle keeps a finished
   racer for as long as any surviving history, or the joiner chain of one, names it: that is exactly what orders its accesses against
   threads still alive. A racer that nothing names is taken out of every clock before its row is used again.
7. **The roots cannot go stale silently:** a table classifies every field of every type that the `Vm` holds (object, cell, row of a table,
   none), and a test compares it with the declarations in the source, so that a new field fails the test until it is classified.
8. **The check of the check:** a test-only option sweeps at every instruction and poisons what it reclaims instead of using it again, so that
   any use of a reclaimed row panics.

**Refused:**
- A generation in the reference and in the object: the number word already carries a version and a seal, the side tables would need one too,
  and a report could no longer name the free without a record for each free, which grows again. It also never reclaims a view.
- Freed contents with a small record kept for each object: still linear.
- Unique handles behind a map: a lookup at each access.
- A count of the references to each object: a cost at each register write.
- A quarantine of the last frees: not exact.

## 4. Files

`values`, `ownership`, `machine`, `vm`, `exec`, `strands`, `sched`, `parallel`, `posted`, `race`, `racespans`, `program`, `oracles`, a new
`reclaim.maxon`; `driver/` for `memory-limit`; `docs/COMPILER.md`, `docs/regions.md`.

## 5. Obligations

Comments and docs with the code. No new diagnostic. No change to `runtime/` or to native code.

## 6. Acceptance

- The most rows held, a count on the run's outcome, is the same at N and 4N iterations for records, strings, views, arrays, byte arrays,
  closures, frozen values, frame boxes, async calls, sends and spawns. Red today: each grows with N.
- The program of the issue stays under a fixed bound, by `// memory-limit`. Red today: 1.5 GB.
- A read, a write and a drop through a stale reference in a frame, a closure and a message, each after enough allocation to force
  reuse, report the free. Each is red with its root left out of the sweep.
- Every pinned report is word for word as before.
- 200 seeds of `fuzz --ownership`, and 200 with the checker's use-after-free and stale-borrow diagnostics silenced: the same holes, the same
  reports.
- No slower than about 2%, by paired times.

## 7. Staging

ONE landing.

## 9. Amendments

- Point 6: a race point alone does not keep a racer. Only a surviving history, a live thread or an unjoined loop does; otherwise one
  racer would be kept for each coroutine that ever sent to a long-lived service.
