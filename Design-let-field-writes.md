# The interpreter reports a change of a `let` field through any road
STATUS: LANDED 4c1af331, 2026-12-23
REV:    1
BASE:   369950d6, tree clean, 2026-12-23

Issue: maxon-lang/maxon#909. Paths are under `maxon-bin/` unless said.

## 0. The problem

`h.first().word.at = 7`, where `word` is a `let` field, changes what nothing may change. The checker refuses it (E2013, E3926).
Where the checker misses a road, `maxon interp` runs the program and reports nothing. Expected: a violation that names the write
and the declaration of the field. A write to frozen contents is reported today, except behind a second shared box.

## 1. The design

**Decided.** Read-only is a property of the *reference*. A reference that lowering makes by selecting a `let` field carries a
**seal** that names the field. Every reference made through a sealed one is sealed. A write through a sealed reference is a
violation that names the write and the field's declaration.

**Reason.** `let` is a property of the path, not of the object: the same box is written legally before it is stored in the field
and after it is moved out. The path exists at run time only as the chain of references, so the reference is where it is recorded.
No check has to know when construction ended.

**Mechanism.**
1. *Lowering says which registers select a `let` field.* `loadField` (`ir/lower_expr.maxon:815`, not where it moves the value out)
   and `fieldAddr` (`ir/lower.maxon:348`) are the only two functions that select a source field to read or lend it. One helper there
   reads `FieldInfo.isVar` and records the result register in two lists of `IrFunction`: `letReads` (by register, as `lengthened` is,
   `ir/function.maxon:336`) and `letFields` (its pool of owner type and field index). They are filled only when the IR will be interpreted.
2. *An assignment to a `let` field goes through the same selection.* `storeField` (`ir/drops.maxon:568`) calls `fieldAddr` first where
   the field is `let`, and stores through that address. The checker refuses each such assignment, so no accepted program changes.
3. *The seal travels in the number word of a reference,* above the version: `n = version or key, plus seal * 2^40`, only where the
   reference word is not 0. Registers, slots, arguments, results, block arguments, captures, coroutine starts and promise values already
   copy `n` (`interp/exec.maxon:97`, `:525`; `machine.maxon:574`, `:714`, `:836`; `strands.maxon:238`, `:512`), so no channel can drop it.
4. *Derivation, one function.* A reference read or taken through a sealed one gets its seal: `loadfield`, `loadat`, `loadbyteat`,
   `fieldaddr`, `elemaddr`, `elemload`, `untagword`, the receiver of a `callwitness`, and the entries that lend (`giveCell`,
   `giveAddress`, `runtime.maxon:40`, `:45`). The outermost seal wins. Two words keep only the seal they were stored with: a lent word
   and a stored address, since what a field only borrows is not inside it. Boxes, arrays, byte arrays and closures are sealed; service
   handles, promises, replies, Strings and the empty case are not.
5. *The check, one function.* `storefield`, `storeat` and `storebyteat` ask it of the reference they write through. For a runtime
   entry, `runEntryHeld` (`entryownership.maxon`) keeps the sealed arguments while the entry runs, and `changed` (`windows.maxon:158`)
   refuses a change of one of them or of what lies in it.
6. *Frozen contents get a seal too,* given by `rt.frozen.get` and by the frozen hop of `execCallWitness` (`exec.maxon:729`). The owner walk
   (`requireMutable`, `sched.maxon:130`) stays: it sees a reference made before the freeze, and the seal sees contents behind a second
   shared box, such as a closure's captures, where `domainOfObject` stops (`sched.maxon:84`).

**The four questions.**
1. *Legal writes.* A write is legal when its reference is not sealed. Construction and whole replacement write through the new box, the
   frame area or the enclosing `var` place, never through the field. `moveat`, `takeat` and every drop are exempt whatever the
   reference is. A value that is moved out, and one that `adopt` stores, loses its seal.
2. *Inside a `let` field:* everything it owns, at any depth: element, payload, field, interface value, closure captures. Not inside: what
   it borrows, a service's state, a promise's contents.
3. *Frozen contents:* point 6.
4. *Tests:* `Options.missesLetFields`, which no command line sets, makes `firstLetField` (`check/paths.maxon:129`) find nothing. The
   program is then checked and lowered as if every `let` field were `var` (section 4).

**Independence.** The checker walks source paths. This check reads one fact of the declaration and follows references at run time. They
share only `FieldInfo.isVar`.

**Limit, stated in the docs.** A reference made *before* the value was moved into the field carries no seal, so a write through it is
not reported. That is a borrow that outlives a move, another rule's subject, and it would be the same defect with a `var` field.

**Cost.** Slot reads and writes, arithmetic, compares and branches: nothing. A store through a reference: one compare. A read through one:
one compare, and one list lookup only if it gave a reference. An entry call: one compare per argument in a loop that already runs.

## 2. Bounds of every walk

| Step | Quantity | Bound |
|---|---|---|
| mark at lowering | none | O(1) for each selected field |
| copy of the lists (`relocationInto`, `copyBlocks`) | registers copied | what the copy already walks; 0 in a native build |
| seal table, once before the run | registers of functions with a mark | the size of the program |
| derivation, check at a store | none | O(1) |
| check at an entry | its arguments | the entry's arity |
| check in `changed`, only with a sealed argument | owners of the changed object | nesting depth, as `Heap.within` |
| field name and place | none | once, for the report |

Limits held by a panic: a version below 2^40, a field number below 2^22.

## 3. The 22 refused cases, and the legal writes

With `firstLetField` off, each write below runs and is clean today, which is why the case fails before the change. This follows from
the `var` form of the same programs being legal (`specs/let-fields-through-lends.md:1196`); the first test run must show it.

| Case (line) | Instruction that writes | Seal comes from |
|---|---|---|
| 29, 125, 383, 475, 578, 618 | `storefield` | `fieldaddr` of the field in the lending method, carried by the result |
| 76 | `storefield` in `advance` | the same, as the receiver argument |
| 171 | `storefield` | `fieldaddr` of `pair`, derived by that of `.0` |
| 209, 256 | `storeat` of `exchange` (`ir/primitives.maxon:1041`) | `fieldPlace` gives a sealed address |
| 300 | `push`: the entry that opens a record; `for mutates`: `storefield` | `loadat` through the sealed address, then the element |
| 343, 816 | `storefield` | the array read out of the field, then its element |
| 433 | `storefield` | the receiver of `me`, returned |
| 528 (interface value, bound) | `storefield` | returned through the witness call and the plain call |
| 658 | `storefield` | point 2 of the mechanism |
| 704 (five writes) | `storefield` x4, `storeat` for the scalar `n` | `fieldaddr`; `exchange` finds the sealed words through the slot of `heldPlace` |
| 772 | `storefield` | `fieldaddr` on the element |
| 864 (four), 1001 (two) | `storefield` | `fieldaddr` in `peek` |
| 917 (four) | `storefield`, `storefield`, `storeat`, `storeat` | the field each method goes through |
| 1058 | `storefield` in `step` | `fieldaddr` in the closure's body |

A run stops at its first violation, so a program with several writes becomes one program for each write: 35 programs.

`peek`, `shapeRef` and the like lend by address only because `placeInSelf` (`check/bodies.maxon:435`, `:445`) also asks `firstLetField`.
Turning off only the refusal would leave `exchange(h.shapeRef(), ...)` with no address, and lowering panics
(`ir/lower_expr.maxon:918`). The switch must therefore sit in `firstLetField` itself.

Legal writes, none reported:

| Write | Why |
|---|---|
| literal into a box, a frame area or the result area | the reference is the new box or area (`placedRecordAt`, `returnPlaced`) |
| loop or reassignment that refills an area | `framearea` gives a fresh reference |
| `copyToPlace`, a `var` field held in place, element `set`, `swap` | the reference is the `var` place or element |
| `free` clearing a box | goes through `release`, not through a reference |
| move out of a consumed value, at any depth | `moveat` is exempt and its result has no seal |
| `var taken = second.word` | held in place: the words are copied to the local's own area; boxed: moved |
| cell and slot reuse | `clearCell` and `set` write the whole number word |
| `for mutates` over a `var` array | the cursor's source is a lent word, so its `let` declaration seals nothing |

## 4. The other questions

**Other ways the meaning can be supplied.**

| Way | Answer |
|---|---|
| interface or witness call, extension, default method, generic instance | the seal is in the argument and the result |
| closure | a captured reference keeps its seal; a closure read out of a `let` field is sealed, so a write of its captures is reported |
| `for` cursor, array view, `async` lent result, parallel loop part | the word is copied whole; the source word of a view or cursor keeps its seal |
| string buffer | changed only after a move out, so the store back through the sealed address is what is reported |
| runtime entry, OS out-parameter | point 5; each one changes its place through `changed` or `restructure` |
| `exchange`, `swap` | the store after the move is reported |
| payload bound in a `match` | sealed when the union is. A payload of a `var` union has no mark: that is the binding's rule, not a `let` field's |
| a service's `let` state | lowered as any field |
| module-level `let` | already reported as a change of a constant (`requireWritable`, `ownership.maxon:417`) |
| `shed` of an overload policy | **a hole of today's checker**, next paragraph |

**Defect found, fixed in this landing.** `@policy self.field` runs `shed(mutates self)` on the field (`stdlib/services/Overload.maxon:21`,
`ir/services.maxon:1185`), and `declarePolicy` (`check/functions.maxon:571`) never asks whether the field is `var`. A `let` field is
changed with no error. Refuse a shedding policy named by a `let` field with E2013 at the annotation, saying to declare it `var`. Every
declaration found in `tests/`, `specs/` and `stdlib/` is already `var`. Release 0.6.0 shipped `@policy` (`RELEASE_NOTES.md:1082`), so the refusal owes an entry under `## Unreleased`.

**Test route.** `Options.missesLetFields` feeds a field of `ast.Project` in `takeProgramFields` (`driver/compile.maxon`), which
`firstLetField` reads. It needs an `uncached` row in `driver/cache.tsv`, as `plant` has. The refusals it removes are raised at
`check/ownership_expr.maxon:849` (E2013), `check/ownership_stmts.maxon:1072` (E3926) and `check/ownership_expr.maxon:561`. Nothing is left
unset, because the check completes. Lowering cannot take a program with errors: `lowerModule` stops (`driver/tasks.maxon:1364`).
E3197 gets no switch: frozen cases stay hand-built IR beside `interp/interp.maxtest:1431`.

**Violation kind.** A new last row of `backend/abi.tsv`: `letField`, "change of a let field". It regenerates `ir/layout_gen.maxon` and
`runtime/layout_gen.maxon` with constants only. No new seed: the seed never compiles `runtime/`.

**Report.** `Violation` keeps the field's number, and `violationText` (`interp/program.maxon:352`), which has the project, writes the
names: `memory-model violation: change of a let field in function F, block bN, instruction #I (IR): the field write changes a place in
the let field 'word' of 'Holder', declared at main.maxon:21, which nothing changes once its object is made`. The place comes from
`TypeEntry.decl` and `ast.panicLocation`, as `letFieldFix` finds it (`check/fixes.maxon:1010`). A type with no declaration in the project gets the names alone.

**IR, back ends, passes.** No new operation and no new flag, so no arm in the back ends, `model/`, `verify` or the printer. Two places
rename registers before interpretation and must carry the lists: `relocationInto` (`ir/relocate.maxon:79`) and `copyBlocks`
(`opt/blockcopy.maxon:173`). `ir/cache_gen.maxon` is regenerated. `ir/fingerprint.maxon` leaves the lists out: they are not code.
`ir.lowerModule` takes `marksLets`, true for `runsLowered(goal)` or `keepsLowered`, and keeps it in `InstanceSet` beside `recordsCalls`.
A self-compile pays one test of a bool for each field selected and two empty lists for each function.

**The 5%.** Two compilers, base and change, on one idle host, run in turn, seven runs each, smallest time. Three programs of about 40
million steps: slots and arithmetic; fields of a boxed record and elements of an array; reads lent through a `let` field. The step
counts must be equal. The first two are held to 5%; the third is reported. The figures go in the commit message, the programs in `temp/`.

**Fuzz.** `lendSealedCase` (`fuzz/lends.maxon:1086`) becomes `breaks = changes`, and a `let` seal expects `letFieldViolation`. A `let`
change that the checker misses is then a hole that the interpreter confirms.

## 5. Refused

- **Owner chain plus a `let` mark on the holder's row.** Covers boxes only: frame areas have no type and no owner. It walks the owners
  at every write, and must be told which writes are moves and drops.
- **Typed frame areas with a written-once bit.** Every legal whole replacement then has to be told apart from a change.
- **A flag on the stores that change a place.** Rests on lowering marking the very store it gets wrong; a missed one is silent.
- **A flag on `fieldaddr` and `loadfield`.** The flag has no room for the field, and with `keepsLowered` the native build shares the IR,
  so it could change what common subexpression elimination merges.
- **A list by instruction index.** Each pass that lays instructions out again would have to carry it. A register keeps its number.
- **A fourth column beside `n`, `r` and `lent`.** One more write for each register set, and arguments, results and coroutine starts copy
  only `n` and `r`, so each would need its own.
- **Reusing `immutability`.** Its name says "frozen", and a fuzz hole could be confirmed by the wrong rule.
- **Switching off each refusal by itself,** or running a program with errors: see sections 3 and 4.

**Prior art.** Go's `reflect.Value` solves the same problem the same way: a value reached through an unexported field carries `flagRO`,
`Field`, `Elem` and `Index` inherit it, and a set panics (`src/reflect/value.go`, read on GitHub, `release-branch.go1.26`; `vendor/go` is
not in this checkout). Adopted: permission on the reference, inherited, checked at the write. Departed: the seal names the field,
because the report must. The interpreter already keeps provenance this way for String views and frame areas. Miri's read-only tags are
the same idea, cited from memory. For the old compiler I searched file names only and found no interpreter and no such check.

## 6. Pieces, all in one landing

| Piece | Files | After | Model |
|---|---|---|---|
| A. The `abi.tsv` row, the lists, the marks, `storeField`, `marksLets`, the two carries | `backend/abi.tsv`, `ir/`, `opt/blockcopy.maxon`, `driver/tasks.maxon` | none | strongest |
| B. `missesLetFields`; the policy refusal with a `tests/errors` case | `check/paths.maxon`, `check/functions.maxon`, `ast/project.maxon`, `driver/driver.maxon`, `driver/compile.maxon`, `driver/cache.tsv` | none; parallel with A | middle |
| C. Seal, derivation, check, report, `interp.maxtest` | `interp/` | A | strongest |
| D. The 35 programs and 3 legal cases, fuzz, `docs/COMPILER.md` ("The interpreter") | `driver/letfields.maxtest`, `fuzz/lends.maxon`, `driver/fuzz.maxtest`, docs | B, C | middle |

A and B leave every program's behaviour as it was, but for the policy refusal. Generated files are regenerated once A and B are joined.

**Acceptance.**
- Each of the 35 programs, read from the spec file and compiled with the switch, is reported as `letField` with the field's name and line. With C undone, each runs clean.
- The 3 legal cases are clean with the switch on and off.
- Hand-built IR, reported: a write through a slot, a call, a result, a block argument, a closure, a coroutine, a tagged payload, an array entry, a byte's address, and the captures of a closure in a frozen value.
- Hand-built IR, clean: a move out and a drop through a sealed address, a store of the moved value elsewhere, and the copy of a lent tuple of sealed parts.
- A lazy argument that writes through a `let` field is reported. This is the test of the two carries.
- Before piece B's refusal, `maxon interp` reports the `let` policy field.
- Undoing each derivation point makes a named test fail.
- `tests/run` and the 200 seeds of `fuzz --ownership` have no report. A sample of sealed cases, compiled with the switch and each alone, is confirmed.

## 7. Not settled by reading: probe first

1. Each of the 35 programs compiles and runs clean with piece B alone.
2. The trees of library modules are still there when `interp` writes a report. If not, their fields get the names alone.
3. No code uses the whole number word of a reference as a plain number. Known readers to mask: `versionOf`, `slotHolds`, `numberRead` (its test
   of version 0 too), `stampWrite`, `keyOf`, `visitWordTag`, `visitUntagWord`, `execTakeAt`, `adopt`. The corpus run is the proof.
4. The 5%, and the C2 time and memory of piece A.


