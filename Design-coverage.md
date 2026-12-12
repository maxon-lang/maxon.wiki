# Coverage: `maxon build --coverage`, `maxon coverage run|report` and `.mxcov` (#412)

STATUS: LANDED fc34a52a 2026-12-12 (REV 2, with R5 and R5b below)
REV:    2
BASE:   e4ded566, tree clean, 2026-12-12

## 1. The problem

Neither `maxon build --coverage` nor `maxon coverage` exists (`docs/DIFFERENCES.md`, "coverage"; `docs/CLI_REFERENCE.md`, "Not yet in this compiler"). The old compiler had both.

The acceptance program is the old `tests/coverage` fixture, a 59-line program whose lines are anchored `nocode`, `eliminated`, `implicitElse`, `dispatch`, `takenArm`, `untakenArm`, `loopHeader`, `hot` and `never`.

- **Expected:** `maxon build --coverage states/main.maxon`, then `maxon coverage run states/main`, prints:
  - a count on `hot` that exceeds `loopHeader`'s;
  - `#####` on `never`, `-----` on `eliminated`, and a blank marker on `nocode`;
  - the implicit `else` arm, counted;
  - one arm per `match` case, with `untakenArm` at 0;
  - a summary that agrees with the rows.
- **Today:** `--coverage` is refused as an unknown option, and `coverage` is an unknown command.

## Rulings (#412, 2026-12-12)

1. **What is counted.**
   - One counter per source statement of the program's authored modules. The library and the runtime get none.
   - One counter per branch arm: each `if` arm, the implicit else included, and each `match` arm in any position.
   - Conditional expressions, `and`/`or` and loops get line coverage only.
   - Counts are exact, not per basic block, and increments are atomic.
2. **The point table is minted from the syntax tree.**
   - One `ast` function lists a module's points in tree order, each with its kind and its owner. The lowering asks this table.
   - A point is identified by its module and a local index. Each authored module has one counter array under a stable symbol, so cached units stay valid and there is no whole-program numbering.
   - Copies made by generic instances and by inlining increment the same counter.
3. **The increment is one IR instruction that no compile decision sees.**
   - It is a dedicated op, emitted with the statement's span.
   - Its machine form uses no allocatable register and makes no call: x64 `lock inc qword [rip+sym+off]`, arm64 LSE `ldaddal` through x16/x17.
   - No pass moves it, merges it or removes it except with its block. It is no barrier to load or store motion, and it costs nothing in the inliner's or the unroller's budget.
   - Invariant: a `--coverage` build accepts and refuses exactly the programs a plain build does, and the program prints and exits the same.
4. **"No code" is read from the line table.**
   - **A count** is the counter, when it is greater than 0.
   - **Eliminated (`-----`):** the owner has code in the image, but no live row carries the statement's span.
   - **Never run (`#####`):** every other point at 0, including a function never called, one dropped by the link, and a generic never instantiated.
5. **Artifacts.**
   - **`<out>.mxcov`** keeps the old frozen format: a 40-byte header (magic, version 1, build id, point count, status), then one u64 per point.
     - The startup code reserves the whole image in `.data`, with its status preset to ABORTED.
     - The build id is the sidecar's code build id, stamped after the link.
     - The data path is the absolute `<out>.mxcov`, and a build deletes a stale one.
   - **The sidecar's coverage section** fills the slot the v12 layout already reserves, with no version bump.
     - Its records use the old 36-byte layout, placed by the same `SourcePlace` the line rows use.
     - Statement rows carry the coverage flag.
   - **`--coverage` requires debug info.** It is refused with `--no-debug-info` and with `debug_info: false`.
6. **One door for the program's own exits.**
   - Main's end, `Process.exit`, the leak exits, panics, aborts and fatal errors all go through one runtime function, which runs the build's at-exit hook and then exits.
   - The startup code composes that hook from the build's options: the bounds-tests report, and the coverage dump with COMPLETED or ABORTED. The bounds tests' output is unchanged.
   - These exits never dump:
     - the helper processes (the Linux reaper, a forked child before exec, the WSL launcher);
     - death by a signal;
     - the scheduler dump.
   - The dump allocates nothing, takes no lock, and fails silently.
7. **Commands.**
   - `build --coverage`.
   - `maxon coverage run <exe> [args…]` deletes the stale file, runs the program through the launcher, then reports.
   - `maxon coverage report <exe> [--data=<file>]`.
   - Both take `--json`, and `run` takes `--timeout=<ms>`.
   - Every mismatch is a refusal.
   - The program's exit code is data in the report, and an ABORTED run is reported as PARTIAL.

**Rules out:**
- a second line map, or counters the encoder observes;
- whole-program indices;
- counters on allocatable registers or through `atomicAdd`;
- a coverage build whose verdicts or behaviour differ;
- per-call-site dumps, or dumps from helper processes;
- `--coverage` on `test`, `run`, `execute`, `interp` or `lint`;
- a sidecar version bump.

## Departures from the old compiler, and why

- **Code that is never called reads "never run" (`#####`), not "no code".** Once `test --coverage` exists, "no code" would hide exactly the untested code that coverage is meant to find. Go and LLVM both report such code as uncovered.
- **Counter symbols are module-local, with no whole-program numbering.**
  - The old compiler numbered every point in the program, so one module's edit renumbered every other module's counters.
  - Here a module's increments name its own array and a local index. A cached unit therefore stays valid, and only the startup code knows how the arrays sit side by side in the image.

## Go sources read

(Filled in by the survey before approval: `cmd/cover`, `runtime/coverage`, `internal/coverage`.)

## 2a. Source facts

These are the full survey reports, kept with the plan:
- the IR, backend, runtime, line table and sidecar: survey A;
- the old compiler, the driver, the tests and the docs: survey B.

What the design rests on:

- **`--count-bounds-tests`:**
  - Its counter is lowered by `ir/primitives.maxon` `countBoundsTest`, as `GlobalAddr` + `AtomicAdd`.
  - Its word is defined by `backend/start.maxon` `emitStartRoutines`.
  - At main's end it is reported by `emitMainGreen`.
  - At `Process.exit` it is reported through the link swap `boundsTestsAtExit` → `rt.reportBoundsAtExit` (`ir/linkswaps.maxon` `boundsTestsSwaps`). The swap is called only from `runtime/sched.maxon` `osExitAtOnce`.
- **Every runtime exit goes through `runtime/output.maxon` `exitProcess`.**
  - The stub exits by itself in `emitRunMainAndExit` and `emitFaultExit` (`backend/entry.maxon`, `entry_arm64.maxon`) and in the testing stubs.
- **`ops.tsv` effect bits** are `Reads Writes Calls Allocates Frees Exits`, plus a generated `Fails`.
  - `opt/fold.maxon` `removable` deletes any instruction whose bits are empty and which cannot fail.
  - `opt/isel.maxon` `knownLength` treats `Writes|Calls` as a barrier.
- **Motion classes** (`opt/motion.maxon`):
  - `quiet` is never hoisted, never merged by CSE, and is not a clobber.
  - Jump threading refuses any non-pure block as a forwarder.
- **Per-op matches that a new op forces a case in:**
  - `opt/motion.maxon` `motionOf`, `ir/effects.maxon` `opEffectOf`, `opt/fold.maxon` `evaluate`, `opt/ssa.maxon`, `ir/uses.maxon` `operandUse` and `backend/classes.maxon` `weigh`;
  - the generated `InstrVisitor` that `interp/machine.maxon` implements;
  - `x64.rules` and `arm64.rules`.
  - `opt/effects.maxon` has no per-op match.
- **Budgets:**
  - The inliner charges 1 per instruction (`opt/inline.maxon` `instrOps`).
  - The unroller's `blockSize` is the instruction count (`opt/unroll.maxon`).
- **Statement lowering is `ir/lower.maxon` `lowerOwnedStmt`.**
  - `visitIfStmt` makes no block for an absent else: the false edge goes to the join.
  - `lower_match.maxon` makes an entry block per arm.
- **Spans carry the declaring module and the node's offset.** An inline copy keeps both, and a generic instance is lowered from its declaring module's tree.
- **Line rows** are made by `CodeUnit.noteSpan`, only when spans are kept (debug info).
  - `backend/lines.maxon` `describeUnit` keeps the rows of live sections.
  - `codeBuildId` is the first 8 bytes of the SHA-256 of the linked code.
- **The sidecar:**
  - It is written by `backend/sidecar.maxon` `writeSidecar`, and `SourcePlace` places rows.
  - `mxdbg/format.maxon` already has the coverage header slots (80 and 84), the 36-byte entry size and the line flag `Coverage = 2`.
  - The writer writes a count of 0, and the reader does not read the table.
- **x64 code:**
  - The `rip` operands exist, but `SymbolFixup` has no addend.
  - The only `lock` forms are `xadd` and `cmpxchg`.
- **arm64 code:** `Ldaddal`, `Adrp` and `AddPageOff` exist, and x16 and x17 are reserved scratch.
- **The syntax tree:**
  - There is no generic walker.
  - Nodes are allocated in pre-order, the parent first.
  - The accessors are generated (`ast/nodes_gen.maxon`).
- **The driver:**
  - Any option falls through to the command as a word, and the command roster refuses an option whose row does not name the command.
  - `debug_info` (a project key) and `--no-debug-info` both reach `buildDescribed`.

## 2b. Spec surface

- No spec file owns coverage, and no corpus case pins it.
- The old corpus lists `tests/coverage/` with its harness, its fixture and 5 `.maxtest` files, and `tests/buildManifest/`'s two refusal tests.
- Two corpus cases are the closest current neighbours: `tests/modules/a-build-that-counts-bounds-tests-writes-the-count-after-main/` and `…-at-process-exit/`.
  - They are command cases: one compiler command, with `// expect-stderr:`.
- A test that builds, runs and checks a report uses a `.maxtest` project that spawns the compiler, as `tests/servers/` does.

## 3. The approach

**Points (`ast`).**
- A new file in `maxon-bin/ast/` mints a module's points in tree order, as statements, `if` arms (then, each else, the implicit else) and `match` arms.
- Each point carries its kind, its node, its owning function and its branch's place.
- The walk is a closed match over the statement kinds, with no default arm.
- `Project` gains the `coverage` flag, which is part of the compile key.

**The op.**
- `ops.tsv` gains one instruction that counts a point. Its operands are the point's module and its local index.
- **Its classification:**
  - a new effect bit `Counts`, so `removable` keeps the op;
  - `Motion.quiet`, so it is not hoisted, not merged and not a clobber;
  - `OpEffect.none`, so the lint tier's facts and their verdicts are unchanged;
  - not `Writes`, so isel's `knownLength` does not take it as a barrier.
- The inliner's `instrOps` and the unroller's `blockSize` charge it 0.
- `ir/primitives.maxon` holds the one lowering helper that both the bounds-tests counter and the coverage counter go through.
- `lowerOwnedStmt` counts the statement, if the table has a point for it.
- Each arm's block starts with its arm's count. With coverage, an `if` without an else gets an implicit-else block on its false edge.

**The machine form.**
- `SymbolFixup` gains an addend, honoured by the x64 rel32 patch and the arm64 page and page-offset patches.
- x64 gains a `lock inc qword [rip+sym]` form.
- On arm64, the address goes into x17 with `adrp` and `add`, 1 goes into x16, and the add is `ldaddal x16, xzr, [x17]`.
- The counter symbol is the module's stable name, `cov.<module>`.

**The image.**
- The start unit lays out the `.mxcov` image in `.data`: the header, then each authored module's array, in module order. Each `cov.<module>` symbol is defined at its array's offset.
- The image also holds the absolute data path.
- After the link, `backend.maxon` stamps the code build id and the point count into the image, and deletes a stale `<out>.mxcov` on every build.

**The exit door.**
- `runtime/output.maxon` gains the door: `exitProgram(code, status)` runs the at-exit hook, then `exitProcess`.
- The hook is a runtime entry that is link-swapped, as `boundsTestsAtExit` is today.
  - The start unit composes it: the bounds report (unchanged, on the exits that print it today), then the coverage dump (`runtime/coverage.maxon`).
  - `rt.boundsTestsAtExit` and its swap go.
- **The exits routed through the door:**
  - main's end (`strand.maxon`, and the stub's `emitRunMainAndExit`), `Process.exit` and the leak exits, all COMPLETED;
  - panics, `runtimeFatal`, `runtimeAbort`, `refuseHashVariable` and the stub's fault exit, all ABORTED.
- **The exits left on `exitProcess`:**
  - `dieOfSignal` (death by a signal);
  - `dumpAndExit` (the scheduler dump);
  - the reaper and the WSL launcher, and `failChild` (helper processes);
  - the testing stubs (`test --coverage` is out of scope).

**The sidecar.**
- `writeSidecar` writes one 36-byte record per point, placed by `SourcePlace`.
- The Eliminated flag is set when the owner has live code but no live row carries the point's span.
- Line rows of a point's span carry `Coverage`.
- `mxdbg/reader.maxon` reads the table.
- `mxdbg/mxcov.maxon` holds the `.mxcov` format, converted from the old `MxcovFormat.maxon`.

**The commands.**
- `driver/coverage.maxon` is converted from the old `CoverageCommand.maxon` and `CoverageReport.maxon`.
  - It launches the program with a deadline in ms, as the test runner's `runExecutable` does.
  - It keeps the old text and JSON formats and the old refusal order.
- `commandline/` gains the coverage command row, `--coverage` (on `build`), and coverage's `--json`, `--timeout=` and `--data=` rows.

**Alternatives rejected:**
- *`AtomicAdd` + `GlobalAddr`* would take an allocatable register, `AtomicAdd` is a clobber, and the ruling rules it out.
- *A `Writes` effect* would make the op an isel barrier, and lint would see an effect.
- *A whole-program point index* would invalidate cached units, and the ruling rules it out.
- *Deriving "eliminated" in the report from line rows* would make the report a second reader of the line map's meaning. The flag is set once, where the live rows are known.
- *A linear scan of the node array for the point table* fails because nodes carry no parent, so the owner and statement position cannot be recovered.

## 4. Blast radius

The area is the task's.
- `ast/`: the points file and `project.maxon`.
- `ir/`: `ops.tsv`, `primitives.maxon`, `lower.maxon`, `lower_match.maxon`, `effects.maxon`, `uses.maxon`, `runtime_entries.tsv`, `linkswaps.maxon`, and the generated files.
- `opt/`: `motion.maxon`, `fold.maxon`, `ssa.maxon`, `inline.maxon` and `unroll.maxon`.
- `backend/`: `x64.tsv`, `arm64.tsv`, the `.rules` files, `classes.maxon`, `unit.maxon`, `linker.maxon`, `asm_*`, `start.maxon`, `entry*.maxon`, `backend.maxon`, `sidecar.maxon` and `lines.maxon`.
- `mxdbg/`: `mxcov.maxon`, `writer.maxon`, `reader.maxon` and `format.maxon`.
- `runtime/`: `coverage.maxon`, `output.maxon`, `sched.maxon`, `strand.maxon` and `README.md`.
- `driver/`: `coverage.maxon`, `driver.maxon`, `compile.maxon` and the cache files.
- `commandline/`: new rows only.
- `tests/coverage/` and `tools/gate/suites/suites.maxon`.
- The docs.

**Implementer partition** (disjoint):
- **P1** (opus): the op, the lowering, the opt classification and both machine forms. That is `ir/`, `opt/` and the backend encoders, rules and linker.
- **P2** (opus): the points file, `Project`, the image, the door, the runtime and the sidecar. That is `ast/`, `start`, `entry`, `backend.maxon`, `sidecar`, `mxdbg/` and `runtime/`.
- **P3** (sonnet): the commands and the report, converted. That is `driver/`, `commandline/`, the conversion of the tests, the gate row and the docs.

P2 depends on P1's op name, and P3 on P2's reader. They run in that order, or with the interfaces stated in each brief.

## 5. Obligations

- Cross-target: the x64 and arm64 forms, rules and stub exits.
- `gate generate` after `ops.tsv`, `x64.tsv`, `arm64.tsv` and `runtime_entries.tsv`.
- No new diagnostic code: the refusals are driver messages.
- `runtime/`: no new `__Raw` built-in or libSystem import, or a seed wall follows. The dump must use the runtime's existing file calls.
- Docs:
  - `docs/COMPILER.md` (a new Coverage section, and the sidecar bullet);
  - `docs/CLI_REFERENCE.md` and `docs/DIFFERENCES.md`;
  - the website's `cli/debugging.md` and `later-releases.md`;
  - then `sync-docs`.
- No `RELEASE_NOTES` entry.

## 6. Acceptance

All of these are red today, because the option and the command do not exist.
- `tests/coverage/`, converted:
  - line states and branch arms, with the anchors as ruling 4 says (`never` and a never-called function both read `#####`);
  - the byte-identical control;
  - the timeouts, in ms.
- Two refusals: `build --coverage --no-debug-info`, and `debug_info: false`.
- Invariance: green threads, a service, `Process.exit`, a panic and an E5001 case, each built with and without `--coverage`, give the same verdict, stdout and exit code.
- A panic reports PARTIAL, and `Process.exit` reports COMPLETE.
- On Linux, a covered program that spawns a child still reports its own counts.
- Unit tests:
  - the reader's refusals (`mxdbg/`);
  - point-table minting (`ast/`);
  - the eliminated derivation (`backend/`).
- Both `--count-bounds-tests` cases stay green, unchanged.
- Cross builds of the corpus for arm64 Linux and for macOS.

## 7. Staging

ONE landing.

## 8. Open questions

These go to the planner for approval:
1. the classification above;
2. the door's routing, including the fault exit and the leak exits' COMPLETED status;
3. the tree walk.

## 9. Amendments

2026-12-12, REV 2. The approval review corrected these facts and changed the design:
- `Motion.quiet` is a barrier to thread, rotate, elements, the licm prefix, select, switches and isel fusion. The counter gets its own `Motion` member, with Rules A and B.
- A module-local index does not keep cached units valid across inlining and generics. Counters are named per owner (R2b).
- The door's statuses are `ProgramEnd`, and the bounds report keeps its own print at main's return.
- The tree walk is generated from the grammar.
- "Eliminated" is judged per owner.

The full text of the rulings follows.
# Planner rulings on Design-coverage (approved with these changes; they override the plan where they differ)

## R1. The counter op's classification
- The new effect bit `Counts` (ops.tsv) is safe. Every opEffects consumer tests a specific bit (isel.maxon:241 Writes|Calls; vectorcalls.maxon:79 Calls; inline.maxon:579,:592,:992 Calls). Only fold.maxon:1298 `removable` tests the whole set, and that is what keeps the op. OpEffect stays `none` (ir/effects.maxon).
- `Motion.quiet` is REFUSED: thread.maxon:603-610 (forwarderShaped; testShaped/passShaped), rotate.maxon:143-145 copyable, elements.maxon:94-103, licm.maxon:183 must-run prefix, select.maxon:80, switches.maxon:272-302 isPure, and isel.maxon:219-228 fusesBefore all treat a quiet op as a barrier. That changes decisions, and E5001's verdict with them, which breaks ruling 3's invariant.
- RULING: add a new `Motion` member `counts`. motionOf and every closed match over Motion (licm `consider`, elements `fits`, …) name it.
  - Rule A: every pass's shape or adjacency test skips a counter exactly as it skips a constant, so each decision is the plain build's. This covers thread, rotate, elements, the licm prefix, select, switches and isel fusesBefore, plus any other "next instruction" pairing in isel/isel_x64/isel_arm64.
  - Rule B: where honouring a decision would drop a counter from a path, the pass copies that block's counters onto that path, in an edge block or a single-successor predecessor. This applies to:
    - a threaded edge, which skips its forwarder (thread.maxon:24);
    - a switch, which leaves the chain's compare blocks unreached (switches.maxon:294);
    - if-conversion (select), which makes the side's update unconditional. The side keeps a block holding only its counters.
  - Copying that runs each dynamic path once is fine, as rotation's header copies, the unroller and the inliner already do.
  - `keyed` is false, it is no clobber (cse.maxon:404-411, copies.maxon:461/499, loops.maxon:66), licm never moves it, and carries `liftable` never lifts it.
  - It costs 0 in inline.maxon instrOps (:539-545) and in unroll.maxon blockSize (:868).
- ONE op for both counters through the one helper in ir/primitives.maxon. Its operands are a counter symbol and a word index; bounds-tests is (rt.boundsTests, 0). This drops GlobalAddr+AtomicAdd (primitives.maxon:142-150).
  - opt/effects.maxon:722 read that GlobalAddr as reaching outside, so a --count-bounds-tests build's effect facts differed from a plain build's. If a verdict changes because of this, name it in the commit as a defect fixed.

## R2. The exit door
- Facts:
  - Bounds is printed at main's return inside rt.mainGreen (start.maxon:200-210), before liveAtMainEnd/checkLeaks, so a leak exit prints bounds and then the leak line.
  - It is also printed at Process.exit (sched.maxon:207-208).
  - It is never printed on a panic, fatal or abort.
- Door: `exitProgram(code Count, end ProgramEnd)` in runtime/output.maxon. ProgramEnd is a closed enum: returned, exited, aborted.
  - Order: take the exit claim first, on every OS (monitor.maxon:251, re-entrant, serialises racing exits); then the hook; then exitProcess.
- The hook is two do-nothing runtime entries, each replaced by a settled link swap, like boundsTestsSwaps today:
  - `boundsAtExit(code)`, called only for `exited`, is settled to the existing stub routine rt.reportBoundsAtExit. rt.boundsTestsAtExit goes.
  - `coverageAtExit(status)`, called for every end (COMPLETED for returned and exited, ABORTED for aborted), is settled to a new stub leaf. The leaf loads the image and path addresses with rAddress (routine_asm.maxon:315) and jumps to `dumpCoverage` in runtime/coverage.maxon.
  - rt.mainGreen's print stays, so bounds output is byte-identical.
- returned:
  - endProcess (strand.maxon:229-235);
  - the stub's exit after rt.runMain or checkLeaks (entry.maxon:217-224, entry_arm64.maxon:164-169, the mainAlone path);
  - the leak exits checkLeaks (output.maxon:171-181) and liveAtMainEnd (strand.maxon:240-246).
- exited: osExitAtOnce.
- aborted:
  - panicWith, panicAt, panicEmptySlot, runtimeFatal, runtimeAbort, refuseHashVariable (hash.maxon:208);
  - the stub fault exit on Windows (entry.maxon:475-485), Linux x64 (entry_linux.maxon:253) and arm64 Linux/macOS (entry_arm64.maxon:370-378). It prints a panic line and exits faultExitCode, so it is a panic, not death by a signal. It calls the door after that line, on the 32 KiB signal stack. A fault with no runtime context (the `wild` path) exits as today.
- Left on exitProcess:
  - dieOfSignal (linux.maxon:206, macos.maxon:166; task 221 owns them — do not touch);
  - the Windows Ctrl handler's exit;
  - dumpAndExit;
  - the reaper (linux_reaper.maxon) and failChild (linux_subprocess.maxon:384);
  - the testing stubs.

## R2b. How the increment names its counter (extends #412 ruling 2)
- A module-local index does not keep cached units valid. An importer copies a generic body or inlines a leaf, an earlier edit shifts the indices, and the summary may not change.
- The increment names `cov.<module>.<owner>`, where owner is the declaring TOP-LEVEL function's stable declaration symbol. Its closures share that group, and the index is local to the owner.
- The start unit lays out one `cov.<module>` array per module, the owners' runs side by side in point-table order, so the module index is the owner's base plus the local index. The sidecar and .mxcov keep module-local indices. (Go: cmd/cover/cover.go:495-515, one counter var per function.)

## R3. The tree walk
- The traversal is a child enumeration GENERATED by tools/gen/grammar into ast/nodes_gen.maxon from the grammar.
- The classification is a closed match over ALL of NodeKind in a new ast/points.maxon, with no default arm.
- Lookup is a dense per-module array from node id to point, with `noPoint` past its end. Checker-made nodes (expansionOf steps re-entering lowerStmt, lower.maxon:366-370) get none, and nothing relies on pre-order allocation.
- Statement points: every entry of a block's statement list except requiresStmt. This covers while/for bodies, try and handler blocks, closure bodies and match-arm blocks.
  - A while point counts entries into the loop.
  - A statement after a block-ender is a point that is never lowered, so it reads ----- (or ##### when the whole owner is gone).
- Arms, for ifStmt and ifTryStmt (try.maxon:406):
  - then, and a written else;
  - an `else if` nested in the else position is the outer if's else arm, placed at the nested if, and a branch of its own, NOT a statement point (old ParserControlFlow.maxon:362-375);
  - the implicit else, on a new false-edge block.
- matchArm, default included, in statement and expression position. An arm counts dispatches only: a fallthrough into it (lower_match.maxon:68-70) does not count.
- condExpr, and/or and loops get no arm points.
- There are no points outside function bodies.

## R4. Eliminated
- A point at 0 is Eliminated when no live row carries its span AND some other point of the same owner has a live row. Counters carry their statement's span.

## (a)-(d)
- (a) SymbolFixup gains an addend, honoured by patchLinkRel32 (linker.maxon:821-825) and both arm64 page patches. It is also serialised in backend/unitfile.maxon.
- (b) defineAt/containing (linker.maxon:581-584) and pieceRva (:874-876) support a symbol at an offset. Add CodeUnit.defineDataAt(symbol, offset), which starts no piece. Liveness is per piece, and the reference to the image head keeps it live.
- (c) The dump must NOT use openFileBytes/openPathBytes/openWide, which allocate, lock or enterBlocking. It uses the calls under them:
  - Linux: __Raw.syscall4(linuxSysOpenat…) (linux.maxon:503), writeHandleBytes (posix.maxon:81), closeFd (linux.maxon:209);
  - macOS: __Raw.callImport3("open"…) (macos.maxon:320), writeHandleBytes, closeFd (macos.maxon:147);
  - Windows: callImport7("CreateFileW"…) (os.maxon:1296), WriteFile (output.maxon:39), CloseHandle (os.maxon:1152).
  - The path is baked in the image: NUL-terminated UTF-8, UTF-16 on Windows. No new built-in or import.
- (d) Nothing in check/ir/opt/backend calls interp. The interp/machine.maxon visit method panics "a coverage build is never interpreted" (orchestrator RULED), and it lands in this commit.

## Risks
1. x64 `lock inc` writes flags, so its x64.tsv row is setsFlags writesMemory.
2. arm64 x16/x17: check that no veneer or far-branch sequence holds them across an instruction. LSE is already assumed.
3. Invariance needs an E5001 boundary case: a loop exactly at its pool, after a predicate join, an if-conversion and a switch chain, with and without --coverage.
4. The start unit needs each owner's point count for cached modules too. It takes them from the point tables (the parse runs before the key, cache.maxon:356).
5. Project.coverage goes into CompileKeyInputs via cache.tsv, then gate generate. The unit file format gains the fixup addend.
6. The CFG changes, so the invariance tests compare stdout, stderr and exit code byte for byte.
7. The door is reached from the signal stack and before the scheduler exists, so the dump fits in about 1 KiB of stack.
8. Bounds-tests moves from lock xadd to lock inc. Both corpus cases stay unchanged.
9. Extra files: tools/gen/grammar, opt/thread, select, switches, rotate, elements, licm, backend/isel*, backend/unitfile.maxon, ir/try.maxon, runtime/hash.maxon, entry_linux.maxon, entry_macos.maxon.

## Go sources read (for the page)
- cmd/cover/cover.go:
  - -mode=atomic (:157-159);
  - preFunc/postFunc (:495-515): a counter variable per function.
- cmd/cover/func.go:83-88: the percentage is over all statements, so never-run code is uncovered.
- internal/coverage/rtcov/rtcov.go and defs.go: metadata per package, fixed at compile time and separate from the counters.
- internal/coverage/cfile/hooks.go:32-36: emitCounterData is an exit hook (RunOnFailure), run from runtime/proc.go:305,:318 at main's return and at os.Exit.
- Departure: Go's fatalpanic exits without hooks (panic.go ~1338), so a panicking Go program loses its counts. Maxon dumps ABORTED, and the report reads PARTIAL.
## R5 (2026-12-12; extends #412 ruling 4 and R4): every coverage point has a span offset of its own

- **Refused:** liveness taken per emitted tally (a counter symbol and index seen in the backend). That was the old compiler's design: MxdbgEmit.maxon's covPointOffsets came from the encoder. #412 ruling 4 rules it out.

- **The defect:** Point.node, keyed by its start offset in pointKey and CoveredSpans (backend/sidecar.maxon:330-366), collides in four cases:
  - an implicit else uses the `if` itself;
  - an else-if uses the nested `if`, shared with that if's implicit else and its condition's code;
  - an empty then or else block falls back to the `if` (blockStart);
  - a then arm, or a written else with statements, shares its offset with its first statement.
  Match arms are already unique. Spans are made only at a declaration start, a statement start or a point's node (lower.maxon:18, :345, :370), so every other token offset is free.

- **Decided:**
  1. **`Point.node` becomes `span` (diag.U32).** It is the offset the point's counter carries, unique to that point, and minted once in ast/points.maxon:
     - statement: its start;
     - case arm: its first pattern, or `default`;
     - then arm: the token that opens the arm. That is the then block's label (ifStmtLabelRef, ifTryStmtLabelRef) or, in the line form, the `then` keyword (wordBefore). It is never the first statement;
     - written else, and else-if: the `else` keyword (today's `place`);
     - implicit else: the condition's first token, exprStart(cond), or the call of an if-try.
     `place` is unchanged, and blockStart goes.
  2. **`mint` refuses a shared span.** If another point of the module already holds the span, it panics with "mintPoints: two points share a span".
  3. **The counter is positioned at its span.** countPoint positions the tally at point.span (an offset-taking positionAt), and pointKey reads point.span. A point is live iff a live row carries its span.
  4. **The debugger sees no change.** In writeRows, a row whose span is an arm's own:
     - is flagged Coverage only, with no LineEntry and no Statement;
     - leaves lastFile, lastLine and lastSpan as they were.
     Every other row keeps the flags a plain build gives it.

- **Rules out:** per-tally or encoder-observed liveness; a synthetic span origin; an arm keyed on its first statement or on its branch.

- **Area:** ast/points.maxon, ast/extents.maxon, ir/lower.maxon countPoint, and backend/sidecar.maxon (CoveredSpans, pointKey, writeRows).

- **Tests:**
  - **syntax/points.maxtest** pins each kind's span token: the block and line forms, an if-try, else-if chains, empty then and else blocks, and match/default. It also pins that no two points of a module share a span.
  - **The new fixture `folded`**, in tests/coverage's branch-arms case:
    - a constant-true condition: the implicit else reads -----;
    - a constant-false condition: the then arm reads -----, and the else arm counts;
    - if / else-if / else whose first condition is constant-true: the else-if and else arms read -----;
    - a match on a constant enum subject: the untaken arms read -----, and the taken arm counts;
    - a live if beside them: its implicit else reads 0, which pins #####.
  - **The same case reads the sidecar's line table** and asserts that no arm row carries a line-entry flag.

## R5b (2026-12-12; amends R5)

1. **Every form of `if` gives its implicit else the span `startOf(if)+1`, the byte after the `if` keyword's first.** This holds for the block form, the line form and the if-try. `place` stays `startOf(if)`.
   - Spans come from three places: a declaration's start, a statement's start and a point's token, and each of those is a token start.
   - A byte inside a two-byte keyword is the start of no node, so the span is free by construction.
   - This liveness key stays (module, offset), with a real origin.
2. **Rows of different functions may share one source place.** A closure's body return and a `spawn` behaviour both do. That is not a defect, and nothing about it changes.
3. **`mint` checks a span only against the other points.** In a counted module, `lower.begin` also asserts that no declaration span is a point's span, and panics with "lower: a declaration span is a coverage point's" if one is.
   - It is the door through which an expression-made function could collide.
   - Statement starts are not checked.
   - No check covers every span, because rows of different functions legitimately share a span.

**The defect it fixes:**
- With the implicit else at the condition's first token, a closure-led condition gives a closure's declaration rows the arm's span.
- CoveredSpans then treats them as arm rows, and writeRows strips their Statement and LineEntry flags. That breaks R5.4.
- The implicit else also reads live whenever the closure is emitted.

**Rules out:**
- a coverage bit or origin kind on the span, which is R5's refused synthetic origin;
- the point index carried in the row, which is the per-tally liveness that ruling 4 refuses;
- the last byte of the condition, or the byte after it;
- a separate declaration span for expression-made functions.

**Departure:** Go and LLVM key coverage by counter, not by the line table.

