# `--sanitize` reports a read of freed memory at any address inside the freed box

STATUS: APPROVED 2026-12-22 (section 9)
REV:    1
BASE:   01cb53d4d250e850f9e8e6de0057dd651f6b9329, tree clean, 2026-12-22

The issue: [maxon-lang/maxon#767](https://github.com/maxon-lang/maxon/issues/767). It is the freed-read part of the access layer that [Design-sanitizer](https://github.com/maxon-lang/maxon/wiki/Design-sanitizer) ([#424](https://github.com/maxon-lang/maxon/issues/424)) plans.

## 1. The problem

A program whose native code loads a field at offset 8 of a box after the box's drop, built with `--sanitize`:

- **Today:** the load gives the poison `0x3F3F3F3F3F3F3F3F`, and the program goes on. It prints garbage or dies on an invalid access. If nothing writes to the box, nothing is reported.
- **Expected:** `sanitizer: use after free at <function (file:line:col)>: a read of a freed <type>`, the `freed at` and `allocated at` sections, exit 66.

## 2a. Source facts

- The pass runs on a copy of refine's output, and only `carries.arrange` and `layout.lay` run after it (`opt/optimizer.maxon:287-320`). No later IR pass creates or moves a load.
- It tests `ElemAt`, `ElemAddrAt`, `ByteAt`, `WordAt`, proven calls and filled `LoadAt`s (`opt/sanitize.maxon:254-267`). A failed test ends in a trap block, so there is no check yet that calls a door and goes on.
- `opt/edit.maxon:231` (`addBlock`) adds a block with parameters.
- A free marks the record quarantined, then fills the box's whole capacity with `0x3F` (`runtime/sanitize.maxon:637-647`). Nothing legitimate writes to the box until it leaves the quarantine, 16 MiB a heap.
- A box over the quarantine's cap leaves at once (`runtime/sanitize.maxon:656`).
- A live box may hold leftover `0x3F` bytes, since `allocUnzeroed` does not clear them, and `0x3F` is also the character `?`. So the value alone proves nothing.
- The page map finds a record only at a box's first address (`runtime/sanitize.maxon:322`). A large box's later pages have no page record.
- Small boxes hold at most 8192 bytes, and larger ones have a page run of their own (`runtime/heap.maxon`).
- An array of few elements holds them in its own box. When it outgrows that room, the room is left as it is and never used again (`runtime/arrays.maxon:266-276`).
- Runtime modules are not instrumented, by ruling. The backend's drop and copy routines (`backend/routines.maxon`) load outside the IR.

## 2b. Spec-surface facts

- `driver/sanitizeheap.maxtest:84-99`: a write after a free, by a probe of the runtime tier.
- `driver/sanitize.maxtest:173,314`: the planted defects, each silent in a plain build and reported alike by the sanitizer and the interpreter. None of them reads a freed box.
- `driver/sanitize_heap.maxtest`: a plain build is byte for byte the build on a runtime with no sanitizer. A runtime hook must be a row of `ir.sanitizeSwaps` whose plain form is empty or one `return`.
- No spec or corpus case pins that a freed read goes unreported.

## 3. The approach

**A poisoned fill with a check at each load.** The fill exists already. The value read is only a filter, and the address decides.

1. **At each load.** Right after a load from an address that may be the heap's, the pass compares the value with the poison at the load's width. If they differ, which is nearly always, the code goes on: one compare and one branch. If they match, a cold block calls `rt.sanitizeRead` with the address and the site, and the code continues when the door returns. The test stands before the value's first use, so a poisoned length or pointer is reported before it is followed. A String or a vector is tested by its first word.
2. **The door** reports only an address inside a box whose record says `quarantined`. A `?`, a leftover fill, a constant and a frame address all return.
3. **From an inner address to its box.** In a small box, the door walks back over the page map's words to the nearest box start, at most 8 KiB, and tests the address against that box's capacity. For a large box, each later page's directory word names the box's record, tagged. It is written at allocation and at growth in place, and cleared when the run is given back.
4. **Reads the runtime makes for the program.** A hook at the entry of each routine that reads a range: copies, joins, compares, hashes, searches, the clone and drop routines, and writes to a file or a socket. It tests the range's first byte with the same filter and asks the same door. An empty range is not tested.
5. **An array's own room, once outgrown,** is poisoned and marked in the array's record, so a read through an address lent into it is reported too.

Rejected:

- **Shadow bytes (AddressSanitizer):** a shadow load and address arithmetic at every access, and an eighth more memory. #424 rules out per-byte checks.
- **A page map lookup at every load (#424's wording for the access layer):** three dependent loads each time, for the answer the poison already gives.
- **Go's checkptr:** checks pointer conversions, not lifetimes. **The race runtime's shadow:** belongs to the concurrency layer.
- **A call at every load:** the live registers are saved around each one.

**Not seen, and to be written in `CLI_REFERENCE.md`:** a read after the box left the quarantine, or of a box larger than its cap; a freed place that was written again before the read (the write is reported when the box leaves); a popped or removed slot of a live array; memory that is not a box of the heap (frames, green threads' stacks); the runtime's own reads other than those of item 4.

**Cost, estimated and not yet measured:** no added memory but a word for each 8 KiB of a large box. In time, a compare and a predicted branch for each load, with the constant it needs, expected well under twice the sanitized run time of today. The spec lane is mostly compiling and starting programs. The spec lane and the ownership fuzz lane are timed before and after; a third more on either brings the design back.

## 4. Blast radius

- `maxon-bin/opt/sanitize.maxon`, `sanitize.maxtest`: the check and its cold block.
- `runtime/sanitize.maxon`, and hooks in `heap`, `arrays`, `strings`, `bytes`, `bytesearch`, `textops`, `hash`, and the file and socket writes.
- `maxon-bin/ir/runtime_entries.tsv`, `ir/linkswaps.maxon`, `backend/abi.tsv`: the door, the hooks, the report's texts.
- `maxon-bin/backend/routines.maxon`: the entry of the clone and drop routines.
- `maxon-bin/driver/plant.maxon` and the driver's sanitizer tests.
- `docs/CLI_REFERENCE.md`, `docs/COMPILER.md`, the flag's help, `website/.../cli/debugging.md`.

## 5. Obligations

- The check uses operations every target has, so x64, arm64 and wasm need no form of their own.
- Generated files through `gate generate`; the site through `sync-docs.mjs`.
- No diagnostic code, no language change, no release note.

## 6. Acceptance

Each is red today because nothing tests what a load read.

- `driver/sanitize.maxtest`, new plants, each reported alike by the sanitizer and the interpreter: a field at an offset other than 0 read after its record's drop; an element read after its array's drop; a String's bytes read after its drop; a read through an address lent into an array that then grew.
- `driver/sanitizeheap.maxtest`: a read at the last word of a small box, of a large box past its first page, and of a large box grown in place; one freed source for each kind of range read. Live boxes full of `?` and of leftover poison give no report.
- `opt/sanitize.maxtest`: each kind of load has its test before the value's first use.
- `driver/sanitize_heap.maxtest`: the byte-for-byte test over a program that uses every new hook.
- By hand, with a fix undone: 276b489b with a text over 15 bytes, 3b4f1f2d, and the join of a freed String once #835 has landed.

## 7. Staging

ONE landing.

## 8. Open questions

1. The filter by value in place of #424's page map lookup at each load.
2. Item 5, which #424 leaves to a later `stale borrow` check.

## 9. Amendments

Rulings on section 8 and on the staging, 2026-12-22:

1. The filter by value is the freed-read check. It takes the place of #424's page map lookup at each load for this defect alone: #424's other access checks (stores, bounds of a box, type) keep their own designs.
2. Item 5 is in: a read of a room that an array has outgrown is reported, for a small array as for a large one.
3. The clone and drop routines of `backend/routines.maxon` come last. If the work that holds that file has not landed by then, they are a second landing.
