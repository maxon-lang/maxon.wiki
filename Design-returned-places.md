# The four sound ways to return a borrowed place are accepted (#923)

STATUS: LANDED f0c27df3
REV: 1
BASE: 1c748624acac1aae90136dd7d511205a0df2f100, tree clean, 2026-12-23

## 1. The problem

```maxon fragment
function either(names Names, first bool) returns borrowed String
	return (try names.get(0) otherwise panic("empty")) if first else (try names.get(1) otherwise panic("short"))
end 'either'
```

is `E3900`, where the same function written as an `if` with two returns is accepted. So are refused: a `for` variable, or a `let` bound to a borrowed result, returned as borrowed (`E3926`, though returning the call itself is accepted); `w.current().createIterator()` of a cursor in a `let` (`E3927`), and the same call chained; and a view in a `var`, whose element is taken to lie in every parameter, so that a caller is refused (`E3186`) for changing one that the result does not use. All are sound. 340 programs on the base compiler found no unsound one accepted.

## 2. What the code says

- Law, summary and the caller's hold ask what an expression or a name stands for in several functions of `check/paths`, `check/lentplaces` and `check/ownership_borrows`, which disagree: `placeBases` calls a conditional and a `match` a value made here; `boundSubject` knows the bindings of a `match` alone; `isUnmanagedView` calls a cursor an owner, where `ast.ownsLendable` does not; `viewPositions` gives up on every `var`, one that is never stored to included.
- The law and the summary (`decideLentPlaces`, computed for a module before any body is checked) change together, or `requireInLentFact` panics.
- A conditional or `match` is lowered as an owner's slot: a String, an array, an interface value or a boxed value given by a branch would be dropped with it, which would free the caller's value.
- A store into a `var` that holds a view may borrow only what its initializer does (`requireHeldBy`). One into a `var` bound to a borrowed result may also be a value that the assignment itself keeps (`madeWithin`), which is a local of the function.
- An interface value, a tuple that holds one, an `ArrayView` and a scalar are copied into the frame when a local is bound to them.

## 3. The approach

**One door, in `check/paths`, says what a name stands for**, and the law, the summary, the holds and `standsFor` ask it:

- a binding of a `match`: its subject, as today;
- a `let` bound to a borrowed result: its initializer;
- a `for` variable: an element of what the loop walks, by the predicate that `recordLoopStandIn` has today;
- a `var`: the union of its initializer and every value stored in it. The union has no order, so a store in a loop is one more member, and one that reads the `var` itself adds nothing. The cost is one table of the stores to each `var`, filled as assignments are typed; there is no flow analysis;
- any other name, a capture above all: itself.

**A value that holds a borrow and owns nothing stands for what it borrows**, by `ast.ownsLendable` alone, where the place is lent to be read.

**A `return` of a conditional or `match` in a function that returns borrowed is a `return` of each branch.** It is judged and lowered so, nested ones too: `return A if c else B` is `if c then return A else return B`. A literal branch is accepted, a made value is `E3926` at that branch, and a branch that gives no value counts for nothing. Each branch takes the paths that a `return` has today, by value, by address and in place, so no operation of the IR and no change of the interpreter is needed.

**What stays refused, with a message that says what to write:** a local that holds a copy in the frame (an interface value, a tuple that holds one, an `ArrayView`, a scalar), a `for mutates` or parallel loop's variable, and a `let` returned from a method that lends to be changed: "return the call itself". The checker and the lowering read one predicate for the copy, moved to `ast`.

Rejected:

- a join slot for the branches, as a `try` with a lent fallback has: it holds what is lent by value only, and a place lent by its address, a tuple and a record in place would each need a join of their own;
- following a `var` by its initializer alone: a value that the assignment keeps would be returned from the frame;
- following a `var` by its last store: it needs flow analysis, and the summary runs before it;
- leaving the `var` refused: its callers pay for it, and the union is cheap;
- a conditional that lends in any position (a `let`'s initializer, a subject, an argument): there a branch moves its value today. It is a task of its own.

## 4. Blast radius

`check/`: `paths`, `lentplaces`, `ownership_stmts`, `ownership_borrows`, `ownership`, `bodies`, `stmts`, `match`, `changes`. `ast/`: `tables`, `flow`, `types`, and the generated cache rows. `ir/`: `lower`, `lower_match`, `lenttuples`. `fuzz/returned`, `fuzz/ownership`. `diag/codes.tsv`. The inference of a literal's elements is not touched. In order, since they share files: the door (shapes 2 and 4), the cursors (3), the distributed return (1), the documents and the fuzzer.

## 5. Obligations

No target has an arm of its own. The descriptions of `E3926` and `E3927`; `docs/SUBSET.md`, `docs/LANGUAGE_REFERENCE.md` and the site's pages. No release note: no program that compiles today is refused or runs differently. The places of our own code that write a conditional as two returns for this refusal take the direct form. A soundness rule changes, so an adversarial review comes before the landing.

## 6. Acceptance

`specs/returned-places.md`, each case red on the base, run natively, under the interpreter and with the sanitizer:

- a conditional and a `match` expression of two elements and of two parameters, for each kind of type; nested; with a literal or a `panic` branch; lent to be changed (`E3900`, `E3926`);
- a `let` and a `for` variable returned: a `let` of a `let`, passed on, a `for` in a `for` (`E3926`);
- a cursor in a `let`, in a `var` and in a chain (`E3927`, `E3926`);
- a view in a `var`, sliced again, in a loop, from a payload and from `self`: the caller changes the parameter that the result does not use (`E3186`); a `var` bound to a borrowed result (`E3926`).

Cases that pin a refusal that goes become cases that run: `error.a-match-expression-gives-what-lies-behind-a-binding`, `error.the-subject-is-a-for-variable` and the reading half of `error.the-subject-is-a-let-bound-to-a-borrowed-result` (`specs/lent-match-bindings.md`), `inAVar` and `either` (`tests/errors`).

Still refused, a case for each shape: a place in a local, one in a temporary, one whose owner is written or moved between the borrow and the return, one through a capture, one across an `await`; and a `var` given a value that its assignment keeps, a copy in the frame, a `for mutates` variable, a fallback's branch, and a scalar lent to be changed by a record that owns nothing.

**The caller's side:** no summary grows. Seven programs of the survey compile today and a summary that named every parameter would refuse them; they are cases.

The ownership fuzzer returns the four shapes, 2,000 programs, and each of these undone must be caught: the union over the stores of a `var`, the refusal of a copy, the guard of a place lent to be changed, the skipping of a branch that gives no value.

## 7. Staging

ONE landing.

## 8. Open questions

None beyond the approval. It takes up what [Design-lent-match-bindings](Design-lent-match-bindings) set aside as "a task of its own".

## 9. Amendments

- 2026-12-23, with the approval, three acceptance cases more: a store into a followed `var` that is no assignment in its own block (from a closure that captures it, through a `mutates` parameter, by a destructuring or a compound assignment) is in the table of its stores, or the `var` stands for itself; where each branch returns from another parameter the caller holds both; a branch that ends the function or the loop (`throw`, `break`) within a distributed return, and the temporaries of the condition are dropped on every path.
- 2026-12-23, facts found while it was built:
  - A cursor stands for what it borrows unless the result is a place that it gives at its address (`lendsAtAddress`; "lent to be read" was too weak: a record that only borrows gives a scalar so), or may hold the cursor itself (`ast.placeLiesWithin`: a borrowed tuple or record that holds it beside what it lends).
  - `ast.returnedForm` is the one decision of what a return distributes over. Each branch is converted to the declared result by itself, so the branches need no type in common. `return panic(..)` alone is accepted. A `try` with a fallback round a whole conditional or `match` is `E3926`: each branch takes its own `try`.
  - An item of a borrowed tuple that is copied where it is read (a view), and an array lent as a view, were accepted and returned by the address of an ended frame. They are `E3926`, with a release note, until #934 gives such a result by its words.
  - Release notes were owed after all: that one, and `E3944` for a `try` round a join of an int and a float range that cannot fail, since the join now keeps the bounds of both.
  - A caller that advances a cursor which a borrowed tuple holds changes the result under it. No oracle sees it; the refusal alone is pinned.
