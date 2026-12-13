STATUS: APPROVED

# Design: compile scaling

Scale measurement reuses the landing's own measurement (`gate selftime` and `gate selfab`: a fresh copy of the compiler, the build cache off, the child's CPU and peak memory, the quiet-machine check, and the post-landing row commit). The old compiler's separate regime (`--note` rows, the `Scale-Note:` trailer, `check-scale-rows.sh`, `scale-rows.yml`) is retired. Ruled in maxon-lang/maxon#415.

## 1. `gate scale`

- A command of the gate, in `tools/gate/scale/`: `./tools/gate.sh scale`, `.\tools\gate.ps1 scale`.
- There is no `maxon scale-test` subcommand and no MCP `run_scale_test` tool. The old developer commands come back as gate steps or commands (`docs/DIFFERENCES.md`).
- `--rungs=<n>` (3 to 10, 6 by default), `--knob=<name>` (grow one knob alone), `--compiler=<path>` (the day-to-day compiler by default).

## 2. The ladder

- One table of growth shapes (knobs), each with a base size. Rung r doubles every knob.
- The generator comes from the old `ScaleCorpus` through `tools/convert/`. `tests/ladders/` is not ported.
- Every rung is built twice with `maxon build --timings`, with the build cache off, `MAXON_MAX_PROCS=1`, `MAXON_PREEMPT=off` and a fresh copy of the compiler. Its executable runs and must print the witness the generator computed.
- **The generator's arithmetic is one `ScaleDomain`.** The old `ScaleCorpus` wrapped `i64` by design; today's `int` traps on overflow. Each mirrored value's alias, arithmetic, comparison and witness spelling belong to one domain with two members:
  - `checked` (`ScaleInt`, which traps). Every template but one tracks through it.
  - `wrapping` (a shared `ScaleWide`, `bits(64)`). Only the long-function working set uses it, and its emitted text is unchanged.
  - A generated function body that can overflow is wrapped once in `try 'arith' ... otherwise panic`, by one helper (`closeArithmeticGuards`), not by a `try` at each site.
  - A test generates every rung up to `mostRungs - 1`.
  - Refused: `bits(64)` everywhere, because it changes what every knob prices. Also refused: bounding the recurrence, because it removes the priced add and compare and lets the optimizer fold.

## 3. One new compiler output

- The `--timings` report gains one line after the `total` row: `heap: <n> allocations made, <n> bytes allocated`, the process's totals read from `HeapStats`. The report is made into text after that figure is read, so the report's own text is not counted.
- There is no per-stage allocation column and no new flag. The gate has one `--timings` reader (`tools/gate/timings`), which selfab's share reader goes through too.

## 4. The verdict

- The difference ratio `g(r) = (f(r) - f(r-1)) / (f(r-1) - f(r-2))` cancels the constant cost exactly.
- The run fails when g of the allocations made at the top pair of rungs exceeds `linearBound = 2.05`. That refuses n log n (about 2.15) and a quadratic stage at about 2.5% of the growth.
- The two builds of a rung must give identical allocations and bytes, or the run fails as nondeterministic.
- Bytes, CPU, peak memory and per-stage times are recorded and printed, never a verdict. CPU gets a WATCH in words when its plain top ratio exceeds 2.30, measured inside the quiet-machine check.
- Ruled out: a verdict on a noisy figure, curve fitting, per-host medians for the verdict, and tuning the bound to pass.

## 5. Recording

- After a landing whose commits the self-compile timing selects, the same step runs `gate scale` with the compiler it just built. It appends a row to a second table of `docs/self-compile-times.md`, "Growth with the size of a program", in the same commit.
- Columns: `Date | Commit | Host | Rungs | Allocations | MB allocated | CPU ms | Peak MB | g allocations | g CPU | CPU ratio | Watch`.
- The landing's `Landed:` line quotes `growth BENT`, `growth NONDETERMINISTIC` or `growth WATCH`, or `growth ladder failed` with the reason. None of them fails the landing.
- **The self-compile watch (#664).** The watch is measured the same way as everything else here: against the measurement's own spread, never a fixed line.
  - `gate selftime` times C2's build of `maxon-bin/`, and its cached rebuild after a touch, five times each. The row holds each figure's median.
  - Each watched figure (C2, Cached, Peak MB) is compared per 1000 lines of `maxon-bin/` with the median of the machine's last five rows that have it.
  - A figure is marked only when its rise is over the wider of two spreads: those rows' spread, and the spread of its own five runs.
  - The fixed 3% line and the line-count window are gone.

## 6. Retired

- `scale-rows.yml`, its `ci-rerun.yml` entry, `tools/scripts/check-scale-rows.sh`, `tools/scripts/lib/scale-tables.sh`, and `.gitattributes`' union-merge line for the optimization log.
- `docs/optimization-log.md` stays as the narrative log. Its old tables are the frozen history of the old compiler's ladder.

## 7. The bends the ladder found

The verdict was not tuned to pass. Each bend was traced to a stage, and the cause was fixed.

- **Modules, O(M) work per module.**
  - Each task held a copy of what it knew (`Known`), and each station's gates were indexed by global task id. Every module pushed an empty gate per task in the compile.
  - Fixed by one frozen view per task (`TaskView`, whose `placeOf` answers each slot), products published once, and gates indexed by the task's seat in its own station.
  - The module order no longer builds an M-long array per module (a sparse reach). Discovery no longer thaws the project's path map for every module.
  - Lookups of a module by id are O(1) (`moduleWithId`).
  - A module task that made nothing new puts no product back.
  - The cache's and the store's reach searches are one reverse search each.
- **Ranges.** The range analysis inside `verify` was quadratic in the guarded accesses of a function (`try` over checked arithmetic). It now grows with the function.
  - An unproven access offers a count guard only where the analysis follows the count.
- **Back end and IR.**
  - Each local's records are clipped to the code of the body that declares it. `LocalHarvest` lists each kind once per function.
  - One block renumbering per function replaces a copy of the block map per block.
  - Immediate dominators are found by Lengauer and Tarjan's algorithm. The dominance-frontier walk stops at a segment that already has the join.
- **Runtime.** A large box's growth counts one allocation, one free and its new size, so the heap line prices it as it is.

## 8. Profiling

- On Linux a profile is valgrind's callgrind of an executable built with `--emit-map`.
- It runs with `MAXON_PREEMPT=off`. Callgrind 3.22 fails an assertion at the return of a signal handler that ran on the first instruction after a switch to a higher stack, which the preemption's `SIGURG` can hit (`docs/CLI_REFERENCE.md`).

## 9. Next steps (not part of this change)

- A `gate check` step, "compile grows linearly", that refuses a bend before main.
- `lint` in the ladder, once the lint work lands.

