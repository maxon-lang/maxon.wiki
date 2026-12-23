# The interpreter reports a read through a reference to a frame area that was given new contents since
STATUS: LANDED 3ffe4266
REV:    1
BASE:   9e6639a3, tree clean, 2026-12-23

## 1. The problem (maxon-lang/maxon#895)

A `let` bound to a variable that a fallback gave held the address of that variable's frame area. When the variable was given
the next tuple, the `let` changed with it (mended at b3c35823). `maxon interp` ran the program without a report, because an
area is one object for the whole frame and a reference to it says nothing of when it was made.

## 2. What the code does (at BASE)

- `frameArea` only names an area: `execFrameArea` gives the same object at each run of the site, with `n` 0 (`interp/exec.maxon`).
- A value is two words, `n` and `r`. Slots, registers, parameters and borrowed fields carry both.
- `interp` runs the IR as lowered: no motion, no merging of areas.
- `storeLocal` and `keepLentTuple` name the area again at each store to a local and give the slot the new address.
- `shapeArea` stores the addresses of a tuple's inner areas before `fillInner` reads the old ones back.

## 3. The approach

- Each run of `frameArea` and of `frameBox` draws a version from the heap's counter; the reference it makes carries it in `n`.
- Each word of an area keeps the version of the reference that last wrote it. A read through an older reference is a
  `stale borrow`. An address that `fieldAddr` takes into an area carries its reference's version.
- A store of the address of the inner area that the word holds already is not new contents. An older outer reference that
  loads it gets an inner reference no newer than itself.
- A reference with version 0 is not checked.
- The areas of an `async` call and of a parallel loop's body are held to the same rule.

Not reported: a change made through the same reference (a field store, `copyToPlace`), which the checker's exclusivity
rules own.

Refused: a version on the whole area (reports a variable that falls back to itself); an IR op that marks new contents
(trusts lowering to mark the places it gets wrong); comparing the words (the report depends on values); the sanitizer (a
compiled reference is a bare address); `--verify-ir` (the reference passes through slots and callees).

## 4. Files

`maxon-bin/interp/`: `exec`, `values`, `ownership`, `vm`, `parallel`, `interp.maxtest`. `docs/COMPILER.md`.

## 6. Acceptance

Reported, and clean at BASE: a read through a reference from before the site's second run; the same through a `fieldAddr`
address; the same of an inner area's word through the old outer reference; the same of a `frameBox`; a reference that a
coroutine holds over a suspension while its caller runs the site again.

Clean: a flat and a nested area copied onto itself; a callee that fills the area it is given; a coroutine that fills its
caller's area across an `await`.

## 7. Staging

ONE landing.

