# A type written with arguments carries the brands of those arguments

STATUS: APPROVED 2026-12-23
REV: 1
BASE: ffd3932b428269012d0fad97721f8198aea79d94, 2026-12-23

Issue: maxon-lang/maxon#921. `B` is `maxon-bin/check/brands.maxon`.

## 1. The problem

```
typealias Xs = Array with Count
typealias Ys = Array with Count
typealias XY = Pair with (Xs, Ys)

function takesXY(p XY) returns Count
...
takesXY(p.flip())   // flip() returns Pair with (B, A): a Pair with (Ys, Xs). Accepted; expected E3005.
```

A type written with arguments has no brand, so whatever comes from it fits every typealias of the same instance. The memory is
safe; the program means something else than its author wrote.

## 2. The rule

An instance written out (`Pair with (Ys, Xs)`, `Array with Xs`, `Map with (String, Xs)`, `Source with Xs`) has no name of its own
and carries the brands of its arguments, as a tuple carries those of its items. It meets a typealias of the same instance, or
another written instance, argument by argument, and is refused only where both sides carry a brand for an argument and the two
conflict. Written `Self` is the brand of what the member is seen through. A conformer used as an interface carries the brand of its
`implements` head. A closure value and a function value carry none, as before. A brand never makes two types differ: overloads,
conformance by type and fingerprints do not see it.

A program that names no typealias of an instance has no brand to conflict, and compiles as before.

## 3. The mechanism

- **One door for a written type** (`brandOfDeclaredType`, B): it records the parts of every written instance, where it records
  those of a tuple and a promise. Every reader goes through the walk that sees a member through an instance (`composedSeenBrand`).
  `ParamSpec.elemBrand`, which held this for arrays alone, goes.
- **Where it is held:** the module's `partBrands`, as a tuple's, for as long as the module's other tables. Cost: one row for each
  argument written, and nothing for a type whose arguments carry no brand.
- **`let F = made`:** the constant holds the function it is bound to, so its parameters and result are that function's.
- **Bounds and heads:** `where S implements Source with Xs` and `implements Source with Ys` keep the brand they write; the bound is
  compared with the head where the type argument is bound, and its body sees members through it.
- **`Self`:** a brand of its own, resolved to the owner's by the walk, which folds the two rules that parameters and results have.
- **Walks:** each visits a pair of type and brand once in a call. `qualifyForeign`, which visits each occurrence today, gets a set.

Changes of what is stored for a module: new `ConstValue.fn`, `ParamBound.brand` and `ExtConform.brand`; new keys in `partBrands`
(a written instance; a declaration and the index of its conformance); a new value of a brand, for `Self`; `ParamSpec.elemBrand` gone.

[[Design-edit-locality]], K3, has a tuple's brand name an anchor and a distance to its node. A written instance's is of the same
kind and goes through the same encoder, so that K3 holds for both.

Refused:
- brand only results seen through an instance: a written parameter would go on meaning nothing, and there would be two doors;
- let a written instance always fit a typealias: that keeps the defect.

## 4. The places

The five of the issue, wider than it says where the same line decides: the arguments of `F(...)` too, a whole `Map` variable, the
body of a bound. A plain field of type `Self` cannot exist (E4014), so that place is a payload, and a field such as
`Array with Self`.

More of the same class, found by reading every place where a declared type is resolved and every caller of `refusesBrand`. The first
four were compiled and are accepted today; the last two are from reading:
- a variable declared without a value, `var a as Xs`, takes a `Ys`;
- the written parameter and result of a closure have no brand;
- a field's default is not judged;
- a conformer of `Source with Ys` goes where `Source with Xs` is wanted;
- a method meets a requirement under another brand than its head's;
- `qualifyForeign` is exponential on a handle over an instance nested in both arguments.

## 5. What is newly refused, and the fix

| Program | Write |
|---|---|
| a result `Array with Ys` where `Rows = Array with Xs` is wanted | `rowsOfYs() as Rows` |
| `p.flip()` where `XY` is wanted | `p.flip() as XY`, or the place as `YX` |
| `var a as Xs`, then `a = ys` | `a = ys as Xs` |
| `(x Xs) -> takesYs(x)` | `takesYs(x as Ys)` |
| a method that writes `Array with Ys` where the requirement says `Rows` (E3016) | `Rows` |
| a conformer over `Ys` at a bound over `Xs` | the head as `Source with Xs` |

A search of the library, the compiler, the runtime and the tools by pattern found none of the issue's five shapes with a typealias.
Each refusal is an entry under `## Unreleased` with its `Fix:`.

## 6. Acceptance

Each case under `tests/errors` is accepted today, and has a twin under `tests/run` with the right brands that compiles and prints.

- `a-result-written-at-other-arguments-carries-its-arguments-brands`
- `a-constant-bound-to-a-named-function-gives-what-it-declares`, and a project of two modules for `lib.F`
- `a-literal-at-a-written-map-parameter-is-held-to-its-arguments`
- `a-conformer-of-another-brand-does-not-meet-a-branded-bound`
- `a-self-payload-and-an-array-of-self-carry-the-owners-brand`
- `a-declared-variable-a-closure-and-a-default-carry-their-written-brand`
- nested 26 deep in both arguments: seen, compared and named; met by a typealias; a handle; a bound

A written instance is named by its arguments as written: `expected 'XY', got 'Pair with (Ys, Xs)'`.
`tests/check/a-result-written-at-other-arguments-takes-no-typealias-from-the-receiver` and
`specs/nominal-generic-alias.md`, `an-inline-spelled-element-carries-no-brand`, pass unchanged.

## 7. Staging

One landing, in three pieces one after another, since they share B: the constant bound to a function; written instances, `Self`,
variables, closures and defaults; bounds, heads and conformers. The adversarial review runs once, over the whole.
Documents: `docs/LANGUAGE_REFERENCE.md`, `docs/SUBSET.md`, whose sentence that an instance written out gives no brand is replaced.

## 8. Amendments

- 2026-12-23, a fact of section 4: a field writes a type or a default, never both, so no default can conflict with a written
  type. The gap is the other half: a field with a default alone has no brand. It takes the brand of its default's value, as a
  module-level `let` and a local do.
- 2026-12-23, `qualifyForeign` is shown: a handle over an instance nested 26 deep in both arguments is refused after 7.0 s, and
  after 1.8 s at depth 24.
