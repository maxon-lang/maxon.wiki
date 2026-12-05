# Audit the duplication in maxon-bin/backend and maxon-bin/opt until the backend-opt ledger is audited
STATUS: STAGE 2/6 LANDED 3b9741ad (REV 2)
REV:    2
BASE:   a79b4d698, tree clean, 2026-12-05

## 1. The problem

`tools/dupes/backend-opt.txt` reads `ceiling 384`: `dupescan` finds 384 groups wholly inside `maxon-bin/backend` and
`maxon-bin/opt`, and 57 more that span them and another area (those are the cross ledgers' groups). Done means the
file reads `audited`, and every group still found has a row with a reason, while every other group has been folded
away without changing what the compiler emits.

## 2a. Source facts (three surveys, one line per group)

Survey files (scratch, not published): survey-A (138 target-specific groups), survey-B (125 other backend groups), survey-C
(121 groups with a place in opt).

| Verdict | A | B | C | Total |
|---|---|---|---|---|
| FOLD | 75 | 59 | 48 | 182 |
| STAY (a ledger row) | 38 | 51 | 33 | 122 |
| DESIGN (split out as a FOUND) | 5 | 2 | 16 | 23 |
| SCANNER (false group) | 20 | 13 | 24 | 57 |

Facts the plan rests on:
- `backend` and `opt` both import `ir` and neither imports the other, so a group with places in both can fold only into `ir`
  or `table`, which is outside the area: DESIGN, for task 12 or a FOUND.
- The scanner skips `_gen.maxon` files but not `x64_golden_gen.maxtest` and `arm64_golden_gen.maxtest`, which are
  generated ("DO NOT EDIT"); 12 groups, among them the largest (1258 tokens), are generated code.
- About 10 groups have places that run from one declaration into the next, and others are runs of one idiom (`let x =
  u.asm.newLabel()`, `export let rax = ...`, runs of `resetCounts`/`clear()` calls, field lists).
- LazyExpander (opt/lazy.maxon) is a copy of the Inliner's block writer and splice: 10 groups, ~1,100 tokens.
- One arm64 decision (does an offset fit the scaled field, the unscaled one, or need the address computed) is made in isel,
  in Asm and in the encoder; likewise "12-bit immediate, else its negation" in four functions.
- Most x64/arm64 Selector twins differ only in their form constant, operand order or register.
- Copies have drifted: the inliner's planInlining/rebuild/forwardsToDispatch panic differently; chooseBody records with `try
  set` where its siblings use `setFlag`; `Copies.lent` uses `enter` where `datumLent` uses `enterAny`.
- Two hand-written merge sorts (locals, debugtypes; a third in opt/switches) duplicate the stdlib's stable sort.

## 3. The approach

A series of landings, each one coherent batch: fold its FOLD groups, lower the ceiling to the exact count the step names,
and preserve behaviour. The last landing writes `audited` with a row for every remaining group.

Fold rules (#460): one decision becomes one function, type or table with the differences as parameters; never a thin
wrapper and never a closure on a hot path; x64/arm64 twins fold only when they differ in data; in a `.maxtest` setup
folds and case lists stay; a design change is a FOUND and its group a row naming the issue; a false group is fixed in
the scanner.

Batches, in landing order (files in parentheses; each batch's file set is disjoint from the batches running at the
same time, and batches that share a file land in the order given):
1. **Backend tests (33):** the arch-neutral MIR emitters and builders, the harness and object-file checks (mir, arm64,
   layout, colour, spill, align, vector256, pe, vexify, codegen, macho .maxtest; testing.maxon).
2. **Entry stubs and green threads (13):** entry, entry_linux, entry_arm64, entry_macos, green, green_arm64, asm_x64.
3. **Routines (15):** routines, routine_asm; one closed RoutineShape for emitDrop/emitCopy; a branch-if-zero helper.
4. *Withdrawn.* The Selector twins are one-line writers over typed X64Form/Arm64Form with different operand slots; a fold over FormID is a thin wrapper and loses the check that a target emits only its own forms. Their groups are rows naming maxon#493.
5. **Selection skeletons, arm64 offset and immediate ways, conventions (23):** isel, isel_x64, isel_arm64, strings,
   asm_arm64, encode_arm64, machine, mir, regs_*; one offset-way and one immediate-way function.
6. **Encoders and assembler references (12 less the golden ones):** encode_x64, encode_arm64, branches, machine, linker, golden.maxtest.
7. **Register allocation, liveness and passes (13):** mir.maxon (`paramOf`/`argOf` for the ~31 sites), classes,
   pressure, regalloc, spill, colour_check, liveness, params_memory, dead, locals (stdlib sort), debugtypes (stdlib sort).
8. **Selection, start routines, link and images (14):** isel, strings, vectorcalls, start, linker, peresources, macho.
9. **Inliner and lazy expansion (18):** one shared Splicer for the Inliner and LazyExpander; the drifted copies made one,
   choosing the stricter behaviour.
10. **SSA, fold, CSE (12):** ssa, fold, cse, thread, select, edit.
11. **Loop passes and the rest of opt (18):** edit, select, switches (stdlib sort), elements, unroll, licm, loops, analyses,
    rotate, optimizer, carries, rules, boxes, frameareas, copies, opt.maxtest.
10b. **Fold.evaluate and Ssa.instr** rewritten as a match naming every opcode, a landing of its own after batch 10.
12. **Audited:** `audited` and the rows (STAY reasons; DESIGN rows naming their issues). It waits for the scanner fix, maxon#491, which re-seeds every ceiling; the 57 false groups get no rows.

Within a batch, implementer pieces on disjoint files run in parallel; batches whose files are disjoint may be prepared
in parallel, landed one at a time.

Alternatives rejected:
- One landing for all 182 folds: one red tree for days, and a WATCH could not be traced to a fold.
- Per-file landings: ~60 landings, and twins in two files fold only together.
- Rows for the scanner's false groups: the ruling says a false group is fixed in the scanner.

## 4. Blast radius

`maxon-bin/backend/**`, `maxon-bin/opt/**`, `tools/dupes/backend-opt.txt`, and the cross ledgers' counts where a fold moves them.

## 5. Obligations

- Cross-target: every fold in a target file has its counterpart in the other targets in the same landing.
- Each landing: the start row is taken on this machine before the first edit, and each landing reports C2 and peak
  memory; a WATCH on a fold means reshape or revert that fold in the same task.
- No user-visible change; no docs, no release notes. A drifted copy made one is a behaviour choice: it is named in the
  commit and tested.

## 6. Acceptance

- Each landing: the duplication ledger step passes at the new exact ceiling; the existing backend/opt module tests, the
  selftest and the focused gate are green; the emitted code is unchanged (the golden tests and the corpus).
- A behaviour a fold makes one (the drifted copies) gets a module test that fails on the wrong choice.
- The last landing: `audited`, every remaining group matched by exactly one row.

## 7. Staging

12 landings, by the fleet's ruling for #460 ("each landing folds one directory or one coherent batch").

## 8. Open questions

1. The scanner's false groups (57): fix them in the scanner, as a task of their own (the scanner is outside this
   area), before the audited landing? The fixes: skip every `_gen.` file; cut a place at a declaration boundary; drop a
   group whose only differences are the arguments of one callee or declared names and types.
2. The Splicer (batch 9) is a new type shared by two opt passes: inside this task, or a design change?
3. DESIGN groups whose home is `ir` or `table` (a shared read count, a SuccessorVisitor edge loader, a row-length
   accessor, a merge sort in `table`): task 12, or FOUNDs?

## 9. Amendments

- 2026-12-05, REV 2, by ruling: the scanner's false groups are maxon#491 (skip `_gen.` files; trim a place's leading `end` lines; a run of one-shape statements counts as one statement), and landing 12 waits for it. Batch 4 withdrawn (maxon#493). A sort folds to the stdlib's only where it stays stable and no comparison closure sits on a hot path. A drifted copy folds only where both behave the same for every input their callers can give; otherwise it is a FOUND fixed first in its own landing with a test. The Splicer is in scope. Every fold whose home is `ir` or `table` is a FOUND and its group a row naming the issue. The arm64 offset and immediate decisions are functions returning an enum in the lowest backend file, no closure. vectorcalls: not a bug; its three declaration-site reports fold in batch 8. Ssa classify/collect are rows naming maxon#492. `create(0)`+reset sites in the area fold in their batches.
- 2026-12-05, the rows of the split-out folds: C1/C5, C13/C33/C58, C18, C119 -> `maxon#460 task 5`; C91, C106 -> `maxon#460 task 10`; A41, A119 -> `maxon#493`; C16/C37/C46 -> maxon#495; C24 -> #496; C50 -> #497; C63 -> #498; C88 -> #499; B52 -> #500; B122 -> #501; A62/A123 -> #502. None is folded here.
- 2026-12-05, staging, by the fleet's rule to land as few times as a task allows: batches 1 and 2 landed (3b9741ad, bef0bde3); the rest land as (i) the backend: batches 3, 5, 6, 7, 8; (ii) any drift fix the opt batches find, its own landing with its test; (iii) opt: batches 9, 10, 11; (iv) 10b; (v) audited, after maxon#491.
