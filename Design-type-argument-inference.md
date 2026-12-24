# A call's type arguments come from declared values, then from where the result goes, then from literals

STATUS: LANDED 1125b489 (a float payload fix of its own: 6306ea41)
REV:    1
BASE:   33344f6d, tree clean, 2026-12-24

## 1. The problem

With `y` a `(String, Amount)`, `later(("food", 12), b: y)` is refused and `later(y, b: ("food", 12))` is accepted
(maxon-lang/maxon#954). So are `take(later(("food", 12), b: ("coal", 3)))`, whose result goes to a `(String, Amount)`, and
`(Box.Message.put(5), 14)` beside a message of a named instance. Each is sound: the literal can be built as the declared type.

## 2. What the code does

- `infer` (`maxon-bin/check/args.maxon`) unifies the arguments in parameter order, and `fixArg` keeps the first type that
  can be named, with no record of whether it was declared or is only what a literal has alone.
- `unifyExpected`, the type that the place of the result wants, runs after the arguments and never overrides one.
- `refusesArgumentsApart` (`joins.maxon`) judges messages before a literal is read again.
- `closeArguments` and `rereadParts` read a literal again for its parameter's final type in any order, so only the choice
  of the type argument depends on the order.
- A float literal alone is a `FullRangeFloat` and a byte string an `Array with Byte`, both named types, so a type alone
  does not say what in it was declared.

## 3. The rule

A call fixes its type parameters in this order:

1. **Declared arguments**, joined by one join.
2. The bounds.
3. **Where the result goes**, for each parameter still open. A parameter is left to the literals where every literal
   argument's own type already goes where the result goes, an interface that boxes it say.
4. The bounds again.
5. **Literal arguments**, by their open forms, joined part by part. An open part gives way to a declared one wherever it is
   written. What stays open takes its default: integers the range they span, floats `FullRangeFloat`, the bytes of a
   byte string `Byte`, and a string, character or bool its own type.
6. The bounds again, then the refusals of today (`E3179`, `E3162`, two instances).

**The join:** equal types are that type. Two named numbers join at their nearest common ancestor, and are `E3180` where they
have none. A sized and a runtime-sized fixed array of one element give the runtime-sized one. Messages and functions join
as `joinOpen` joins them. A type and an interface it implements give the interface. Otherwise the first stands and the
other is refused where it goes, naming both.

**The open form** of an argument is its type with `erasedTy` at each part that no declaration states, the representation
that open messages have. It lives inside `infer` alone: it is never a node's type, a call record or a type argument.

**Where the result goes wins over a declared part inside a literal.** Tuples, arrays and maps are invariant, so a
`(String, Tiny)` is no `(String, Amount)` even where `Tiny implements Amount`, while the literal `("a", tiny)` is one. This
order refuses strictly fewer programs. A declared argument still beats the result, since a value cannot be built again.

Rejected:

- An order in which the first argument stands between a literal and a declared value: it is the defect.
- A hole type of its own, or a tree of holes beside the types: each needs a second unifier or an arm in every match over
  the built-in kinds.
- Choosing whole types only: `((1, amount), (amount, 2))` needs a part from each.

Sources: Go's `types2` unifies typed arguments first and considers untyped constants last (`infer.go`), and prefers a named
type over a type literal whatever the order (`unify.go`). The old compiler had a plain number adopt an alias in any order.

## 4. Files

New `maxon-bin/check/opens.maxon` (`openForm`, `joinGiven`, `openDefault`); `check/args.maxon` (`infer`, `fixArg`,
`joinDirectArgs`, `literalSpans`, `unifyExpected`); `check/joins.maxon` (`refusesArgumentsApart`, `isOfBareLiteral`). How a
call reads its arguments (`checkedArgs`) changed too: see the amendments.

## 5. Obligations

`docs/SUBSET.md` ("Calls infer"), `docs/LANGUAGE_REFERENCE.md`, `docs/DIFFERENCES.md`, the site's generated pages, the
duplication ledger, and `RELEASE_NOTES.md`.

## 6. Acceptance

`tests/run/a-literal-argument-takes-a-declared-type-in-every-order.maxon` holds the accepted programs, each in both orders.
Red today: each is `E3005`, `E3179` or two instances. The refused programs, each with one text in both orders, are two
declared types that differ (`E3180`, `E3005`), a number outside the declared range, and messages of two named instances.
Reading a literal again stays linear in how deep calls nest.

## 7. Staging

ONE landing. The programs it refuses that compiled before are in the amendments.

Beside it, not in it: the elements of a literal and the branches of a conditional or a match outside a call follow the
same rule (#927).

## 9. Amendments

2026-12-24, facts found while it was built:

- An open number is held as its own range in a form, not as the erased type. Beside an alias in another literal it takes the
  alias where that holds it, and otherwise both span: `later(("a", 500), b: ("b", n))` gives `int(0 to 500)`. Beside a declared
  argument, 500 is refused where it is written.
- An integer beside a float inside literals is read as a float. Two arguments that are an integer and a float stay `E3179`.
- The join takes every part at a place at once, the declared ones first and then the bare numbers. Taken two at a time, three
  arguments gave a verdict that depended on their order.
- Each column judges its own numbers: a number that no word holds is refused whatever another column declares.
- A generic call, case or message given as the argument itself, whose type arguments only literals fixed, is read again for the
  type that the call fixes, and at once for it where the place of the result states it.
- The literal payloads of a bare message and of `T.fromName` follow the same rule.
- A few programs that compiled are refused: a type parameter that a literal and a value of an alias both name is of the
  alias in either order, so `lastOf([2.5], b: price())` is a `Price` where it was a `FullRangeFloat`. The release notes say so.
- Reading nested calls again grows about quadratically in the worst shape, and never exponentially.

