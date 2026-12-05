# A fix a tool applies keeps the program's meaning (#455)

STATUS: APPROVED 2026-12-05
REV:    1

## The cause

`diag.Fix` does not say whether its change is the only one that keeps the program's meaning, so each producer and each driver decides alone, and they disagree. `changesProjection` withholds a copy, while about twenty producers write one whenever the type is `Copyable`. On code brought from the old compiler, `maxon fix` therefore wrote `.clone()` where the old program shared one value. The program then printed something different. Old Maxon's records were shared, and each name saw the other's writes.

## The design

1. **`fix`'s contract.** A fix that a tool applies without asking is the one change that keeps the program's meaning. Such tools are `maxon fix`, the language server's fix-all and `lint --fix`. For code brought from the old compiler, the meaning is the one the old compiler gave it. Where two or more changes are possible and differ in what the program does, the tool applies none, and the diagnostic's message names each choice.
2. **A fix says which it is.** `diag.Fix` carries one field with two values: the only change, or a choice. The producer sets it. `maxon fix` and fix-all apply only the first. The language server offers both as quick fixes and marks only the first as preferred (`CodeAction.isPreferred`).
3. **When a copy is the only change.** A fix that writes a copy (`.clone()`, the shadowing `let x = x.clone()`, `thaw(...)`, `.toArray()`) is the only change exactly when no program can tell the copy from a share. That holds in two cases:
   - **The type cannot be changed in place.** Such types are:
     - a scalar, a `String` or a `Character`;
     - a type whose copy is another holder of the same value;
     - a record, union, tuple or `Option` whose every field (or payload, or element) is a `let` of such a type.

     A collection, an interface value, a type parameter, and a record with a `var` field at any depth can be changed in place.
   - **The source can never be seen to differ.** Such a source is a constant laid out in the data, a part of a frozen value, or a part of a temporary that dies at the end of its statement.

   Every other copy is a choice. One predicate in `maxon-bin/ast`, beside `sharesOnCopy`, answers the type half. One constructor in `maxon-bin/check/fixes.maxon` builds every copy fix from the type and the source's standing, and sets the field. No producer builds a copy fix on its own.
4. **The message for a choice names both changes.** Copy with `.clone()` when the two values may change apart. To keep one value, pass it `mutates` to what changes it, or take it `consumes` and hand it back. This is one row of `messages.tsv`. No new error code: E3900, E3901, E3102 and E3186 keep theirs.
5. **One flag of `fix` applies choices too.** Only `fix` over the spec files and the library's regeneration pass it. A person's `maxon fix`, or the converter's, never does.

## Ruled out

- A fact about what the rest of the program does to a destination field. It is unsound: it misses a change of the original, a field moved out or lent, and a mutator in an importing module. It is also not a property of the module, so the language server's store could not key it.
- Withholding a copy by its destination.
- Keeping the copy and rewording the message.
- A choice with no `Fix` at all.

The other fix kinds (cast, `bind`, `var`, `consumes`, `mutates`, `match consumes`, `try`, the endings) are classified with the same field separately.
