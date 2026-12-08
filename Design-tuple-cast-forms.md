# A tuple cast converts each element through the scalar cast's one decision
STATUS: LANDED 49586ca3
REV:    1
BASE:   5f4fb81f, tree clean, 2026-12-08

Issue: maxon-lang/maxon#98 (rules 1-4, as amended by ruling 9; rules 5-8 are withdrawn).

## 1. The problem
A tuple `as` cast decides each element's conversion in its own code, apart from the scalar cast.
- `checkTupleCast`, `tupleConverts`, `tupleConversionFails` and `convertElements` walk the elements apart from `checkCast`.
- A tuple-literal operand's elements go through `coerce`, not the cast.

The two decisions disagree:
- An element that the scalar cast accepts is refused: an interface box, a handle widening, a recovery that fails with `CastError`, and a function-shape rebrand.
- An element that the scalar cast refuses is accepted: through `coerce`, a character literal or an enum with raw values in an integer column.
- An integer alias spelled from two modules is retagged by the checker but copied by the lowering.
- A cast between `T` and `frozen with T` gives E3131 or E3009 depending on the shape, where an assignment gives E3005 with the `freeze`/`thaw` fix.

Proof that it is fixed: each element form of `castForm` is accepted or refused as `element as T` is, and a rebrand element makes no copy (a tests/ir case).

## 2a. Source facts
The survey report holds the facts, with file:line for each.
- **Element records:** the box's conformance check is keyed by offset, and a recovery's failure is recorded once per cast, so an element needs no node key. The cast node must reach `ir/instances.visitSites` (`recordUse` on the cast). `lowerBoxed` splits into a node part and a type-level boxing helper. Owner into handle is node-only, because `ownerIntoHandle` needs the operand to be a place.
- **The two-module alias:** context.maxon:626-630 decides the retag, and expr.maxon:1157-1158 writes `rebrands`. `tupleConverts` (types.maxon:2413) compares `a != b`, so lowering goes through `convertedTuple` (lower_expr.maxon:370-371) and copies (:390).
- **Duplicates to fold:**
  - the element walks: `tupleConverts`, `tupleConversionFails`, `convertElements` and `checkTupleCast`;
  - `laidout.datumCastForm` and `datums.datumCast`;
  - the E3131 arm, written twice;
  - E3910's text, at captures.maxon:141 and context.maxon:1590.
- **coerce** is check/context.maxon:865. It is not changed.
- **cache.tsv:** no row is needed.

## 2b. Spec surface
The survey report, taken at BASE, holds it.
- The cases live in specs/tuples.md (:64-87 prose, :4494-5530 cases) and specs/type-casting.md :32-42.
- The E3226 and `immutable` cases (:5160-5530) stay skipped as rules 5-8 material.
- :5101 (brand-only shares the record) stays skipped: a value has one owner, so a rebrand moves the operand.

## 3. The approach (ruled by the orchestrator, ASSIGN 151)
- **The classifier.** A closed `CastForm` from `ast.castForm(tt, reads, src, target)` replaces `castRebrands`, `tupleConverts` and `castRecovers`. Its members:
  - rebrand
  - integer fit
  - integer to float
  - float fit
  - interface box
  - handle widening
  - recovery
  - family
  - tuple, holding its element forms

  It is total over the pairs the checker admits and panics on any other. Every pass matches it with no default arm, and a retagging pair never converts.
- **The check.** `castBetween(at, src, target)` holds `checkCast`'s type-level tail. `checkTupleCast` keeps the arity check and recurses through it. Node-only work stays at the node.
- **Literal operands.** A tuple literal's elements go through the node entry with the column's type, never `coerce`, and the literal is built at the target type.
- **Lowering.** Every cast takes its operand, except a place rebrand, which reads it (ruling 10).
  - A cast that can fail runs every fit and every recovery's type test on the whole operand before any element changes. A failure leaves an owned local that is the whole operand holding its value, and drops any other operand whole.
  - The per-form lowering moves the taken elements into the target record and frees the operand's record without dropping them. Cast lowering makes no copy.
  - One boxing helper serves both the node and the element.
- **Ownership.** The ownership pass reads only the form's `canFail`. `ast.recoveredLocal` is the one kept-on-failure predicate for every form that can fail, and the cast arm has three arms: kept-on-failure local, place rebrand, consume.
- **Frozen targets.** `T` vs `frozen with T`, at any depth, is E3005 with the freeze/thaw fix, given in castBetween.
- **E3910** becomes one messages.tsv row.

**Rejected:**
- Keeping a tuple-only walk beside the scalar decision: it is the duplication that makes them disagree.
- Recording element boxes per synthetic node key: an element has no node, and the form carries what lowering needs.

## 4. Blast radius
One implementer. The files are the orchestrator's list:
- maxon-bin/ast/types.maxon, or a new ast/casts.maxon;
- check: expr, floats, interfaces, handles, literals (under a cast only), context (`retags` and E3910), captures (E3910), ranges_expr, ownership_expr, laidout;
- ir: lower_expr, interfaces, datums, and instances (`recordUse` for the cast);
- diag/messages.tsv;
- specs/tuples.md and specs/type-casting.md;
- tests/;
- docs: LANGUAGE_REFERENCE, DIFFERENCES, BNF_SYNTAX if its `immutable` element is stale, and SUBSET if it states a tuple rule;
- RELEASE_NOTES.md.

Not touched: coerce's own rules, instantiateGeneric, backend/ and interp/.

## 5. Obligations
- No new diagnostic code.
- The E3910 messages.tsv row.
- No generated file, unless Typing gains a field (then regenerate).
- The docs sources, then sync-docs.
- An `## Unreleased` entry (see 6).

## 6. Candidate acceptance (red today)
- Spec cases in specs/tuples.md, one per newly accepted element form: a function element, an interface box element, a handle widening element, a recovery element that succeeds, one that fails with CastError, and nested tuples of these. Each is refused or mis-lowered today.
- A literal enum element giving E3009 (today: accepted through coerce, or E3005).
- A frozen-target refusal giving E3005 with the freeze/thaw fix (today: E3131 or E3009).
- A tests/ir case: a tuple cast whose element is an integer alias spelled from two modules has no copy (today it copies through convertedTuple).
- The "Casts" prose of specs/tuples.md and specs/type-casting.md is rewritten.
- **RELEASE NOTES (owed).** Since 0.6.0, `coerce` accepted four element kinds under `as` that `element as T` refuses:
  - a character literal into an integer column;
  - an enum with integer raw values into an integer column;
  - an enum with float raw values into a full-range float column;
  - a constant collection `let` refit into a container column.

  The entry reads: "A tuple literal under `as` checks each element as `element as T` does", with the Fix: "convert the element first, or annotate the binding instead of casting".

  A service's owner into its own handle column stays accepted through the node entry; this is confirmed in the red read.
- **RELEASE NOTES (owed, ruling 10).** "A tuple cast takes its operand, as `let` does": the source cannot be used after a cast that converts an element, and a borrowed tuple cannot be cast. Fix: cast a copy, `t.clone() as T`.
- Ruling 10's cases:
  - a recovery element of a non-Copyable interface, succeeding and failing;
  - a `noncopyable` record element beside a converting element;
  - an owner element beside a converting element;
  - the use-of-moved refusal after a converting cast, with the `.clone()` fix;
  - a borrowed-operand refusal;
  - no tuple cast lowers to a copy instruction.

## 7. Staging
One `/land`.

## 8. Open questions
None. The orchestrator ruled the decisions in ASSIGN 151.

## 9. Amendments
- **2026-12-08, ruling 10 (#98):** a tuple cast takes its operand, and no cast copies. A converting tuple cast had deep-copied its source with no proof that it was Copyable, which trapped on a non-Copyable interface element. §3 and §6 above carry the rule. The general guard at the copy itself is #579.
