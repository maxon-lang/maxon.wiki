# What a match binds may be returned as borrowed where its subject may be lent
STATUS: LANDED 5ce67c8b, 2026-12-23
REV:    1
BASE:   52b0ca5d06a3e71feeed364a0956221f773a6e78, tree clean, 2026-12-23

Issue: maxon-lang/maxon#918, which holds nine whole programs with today's errors. Paths are under `maxon-bin/`.

## 1. The problem

A function that `returns borrowed T` cannot return what a `match` binds in a place of `self` or of a borrowed
parameter (E3926), though the payload lies in the subject, which outlives the call. A type whose data sits in
a field that may be absent therefore cannot lend it.

## 2a. Source facts

- Four return laws take any root that is not a parameter for an owner: `requirePlaceLent`
  (check/ownership_stmts.maxon:1290), `valuePositions` and `viewPositions` (check/lentplaces.maxon:150, :163),
  and `refusesUnlent` (check/ownership_borrows.maxon).
- A binding that is not `mutates` is a copy of the payload's word or handle (`borrowPayloads`,
  ir/lower_match.maxon:136), and an ordinary borrowed result is that value (`visitReturnStmt`, ir/lower.maxon:682).
- A result lent to be changed is an address. `payloadAddress` (ir/lent.maxon:192) gives a slot of the frame for a
  niche or a tagged union, and a real place for the other forms.
- The arm holds its subject (`matchOwn`, check/ownership_stmts.maxon:1697): changing or moving it there is E3186.
- `Typing.lentSubjects` (ast/tables.maxon:1281), filled by `noteLentSubjects` (check/match.maxon:176) while typing,
  maps a `mutates` binding to its subject. It exists when the summary of lent places runs; `OwnStandIn` does not,
  and also serves `for`.

## 2b. Spec facts

- No case in `specs/` or `tests/` pins today's refusal of a match binding. The pinned "lies in the local" cases
  are `let` and `var` locals and `consumes` parameters, and stay.
- `docs/SUBSET.md` ("A function can return a borrowed place") names a match binding under E3926; the ownership
  fuzzer quotes that sentence (fuzz/ownership.maxon:207).

## 3. The rule

A binding of a match that does not consume its subject owns nothing: it stands for a part of the subject.
Wherever the check asks whether a place outlives the call, the binding is answered by its subject under the same
law, however deep matches nest. A binding of `match consumes` is owned by the arm and stays refused.

A `mutates self` method lends through a `mutates` binding only, and lends what lies behind the payload (a field, an
element). It lends the payload itself only where its type names no type parameter and is held in place.

Mechanism: note every named binding in the table of subjects, and ask it through one door that all four laws share.
No change in `ir/`. Nothing new makes a borrow stale: the arm's hold on the subject already does.

Refused:
- a list of the subject forms allowed: it would miss the next form;
- `OwnStandIn` as the source: it also serves `for`, and does not exist when the summary runs;
- judging the payload itself, lent to be changed, by the union's representation: the verdict of a generic would
  change with its instance;
- giving such a payload a real place in lowering: a tagged word contains none.

Out of scope, each a task of its own: a match or conditional expression that gives a borrowed place (form 5: it is
about what the expression gives, with or without a binding, and needs new lowering), and returning a `for` variable
or a `let` bound to a borrowed result.

## 4. Files

1. The table and the door: check/match, check/paths, check/changes, ast/tables, and what `gate generate` writes.
2. The law to read, and the summary: check/ownership_stmts, check/lentplaces. Together, or `requireInLentFact` panics.
3. The law to change: check/ownership_stmts.
4. A value that holds a borrow (a cursor payload returned by value is E3927 from a match statement and accepted from a
   match expression; same cause): check/ownership_borrows and its callers.
5. The fuzzer: fuzz/marked, fuzz/ownership and its test and pinned text.
6. Specs, docs, diag/codes.tsv.

2 and 4 need 1; 3 needs 2; 5 needs 2 and 3.

## 5. Obligations

`gate generate`; `docs/SUBSET.md` and `docs/LANGUAGE_REFERENCE.md`, then the website's copy; E3926's row in
diag/codes.tsv. No new code, no change to `runtime/`, no breaking change.

## 6. Acceptance

Accepted, natively, interpreted and under `--sanitize`; each is E3926 today because the binding is taken for a local:
- forms 1, 2, 3, 4, 8 and 9 of the issue;
- a `mutates` parameter, an element, a nested match and another call's result as the subject;
- the payload whole, its field, its element, and a lent tuple of two bindings, over every form of union;
- a scalar returned after the subject changed;
- through a `mutates` binding: a field, an element, and a record held in place returned itself.

Refused:
- E3926: a subject that is a local, a value made here, a `consumes` parameter or a `for` variable; a binding of
  `match consumes`; a result boxed to an interface; `let x = n.f` then `return x`; a cursor made here (form 6);
- E3926 to be changed: a plain binding (with the fix that marks it); the payload itself of a String, tagged, niche or
  generic union; what lies in a `let` field or a frozen value; a subject in a parameter;
- E3186: the subject changed in the arm before the return; the lender changed by the caller while the result is used;
- E3900: forms 5 and 7. E3927: a cursor from a binding whose subject borrows a local.

Fuzzer: a door that returns payloads, 200 seeds clean. It finds holes with the subject left unjudged, and with the
refusal of the payload itself undone.

## 7. Staging

ONE landing, after #917, which changes check/ownership* too.

## 8. Open questions

None.
