# SIMD in the language: vectors of 128 bits that a program holds, computes with, and reads from its arrays

STATUS: approved, not started. The maintainer ruled on 2026-12-24.

Feature issue: [#1023](https://github.com/maxon-lang/maxon/issues/1023) · Priority: P2

Read against `origin/main` at 5ee9c2f587. Line and file names are that commit's.

## Goal

A program blends a row of pixels 16 bytes at a time. It writes no `try` and no unsafe code, and gets the same bytes on
every target.

- **Done when:** `blendRow` of "What it looks like" compiles as written; it equals the scalar version byte for byte on
  x64, arm64, WebAssembly and under the interpreter; a 4K frame takes at most 1.25 times what the same loop takes in Rust with
  intrinsics; and `docs/` describe the types.
- **Not the goal:** vectors of 256 bits or more, vectors made by the compiler from a scalar loop, fused multiply-add, or a
  library of mathematics over vectors.
- **Between two designs that both satisfy a stage, take** the one whose result is the same on every target, then the faster.

## Rulings

All seven were ruled by the maintainer on 2026-12-24.

| # | Question | Ruling |
|---|---|---|
| 1 | How is a vector type written? | **A fixed set of built-in types:** `U8x16`, `U16x8`, `U32x4`, `I32x4`, `F32x4`. The other form, `Vector with 16 Byte`, reads like `FixedArray with 16 Byte` but promises combinations that no processor has. A type is added with its first user. |
| 2 | Maxon's `+` never wraps, and lanes do. What does `+` mean on integer lanes? | **Nothing: it is refused.** The program writes `wrappingAdd` or `saturatingAdd`. Operators stay where they cannot surprise: `and`, `or`, `xor`, `not` and `shr` on unsigned lanes, and `+ - * /` on `F32x4`, which follow IEEE 754 as `float` does. |
| 3 | Where may a vector live? | **Anywhere a `float` may**, as a value of 16 bytes with nothing to drop. S2 allows locals, parameters and results. S6 allows the rest. |
| 4 | What may a program assume of an x64 processor? | **SSSE3 and SSE4.1** (x86-64-v2). `floor`, `ceil` and `round` already compile to an SSE4.1 instruction with no test. A program that uses vectors checks once at its start, and says what is missing. |
| 5 | WebAssembly has vector instructions from Chrome 91, Firefox 89 and Safari 16.4. The plan of `wasm32-js` promises Chrome 85, Firefox 79 and Safari 15. | **Raise its floor to the newer set.** An engine checks a whole module before it runs, so a program cannot test and fall back. The alternative is to raise it only for programs that use vectors, at the price of two lowerings. |
| 6 | How is a 32-bit float written? | **A new primitive, `float32`.** An alias such as `float(f32.min to f32.max)` is a double with a range check, and packing it would silently drop digits. `as` converts to `float32` and rounds. |
| 7 | Must the UI wait for S6 and S7? | **No, for S1 to S5.** The renderer uses nothing of S6 and S7. The UI and its stages U1 and U7 wait for S4 and S5, which wait for the rest. |

## Design

### 1. What it looks like

Source over destination, premultiplied, on one row inside a larger picture:

```maxon
function blendRow(mutates dst ByteArray, src ByteArray, start Count, until Count) requires start <= until and until <= dst.count() and until <= src.count()
	let alphas = U8x16.of(3, 3, 3, 3, 7, 7, 7, 7, 11, 11, 11, 11, 15, 15, 15, 15)
	var i = start
	while i + 16 <= until requires i <= until 'pixels'
		dst.writeU8x16(i, value: over(src.readU8x16(i), below: dst.readU8x16(i), alphas: alphas))
		i = i + 16
	end 'pixels'
	let last = over(src.readU8x16UpTo(i, end: until), below: dst.readU8x16UpTo(i, end: until), alphas: alphas)
	dst.writeU8x16UpTo(i, end: until, value: last)
end 'blendRow'

function over(above U8x16, below U8x16, alphas U8x16) returns U8x16
	return above.saturatingAdd(below.scaledBy(not above.shuffled(alphas)))
end 'over'
```

### 2. One bounds proof for a row

- **Reading and writing a vector are rows of `builtins_functions.tsv`, as `readWord64` is.** Each has a checked form that
  throws, and a proven twin that is one instruction. `requires=room width=16` is all the range analysis needs.
- **The end of a row is `readU8x16UpTo(at, end: e)`.** It reads the bytes from `at` up to `e`, at most 16, with zeros after them.
  `writeU8x16UpTo` writes the same bytes and no others. Both need `at <= e <= count()`, which is the requirement `range` that
  `slice` has already.
- **None of #377, #441 or #442 is needed.** The clause on the function proves every access in the loop and in the tail (run,
  see Evidence). The caller proves the clause, with one `if` for each row where nothing else does.

### 3. The operations

The meaning of an operation is what it gives on lanes. Where processors differ, the language picks one answer and the back
end pays for it.

| Operation | On | x64 | arm64 | WebAssembly |
|---|---|---|---|---|
| `of`, `splat`, `lane(n)` | all | moves, `pshufb` | `dup`, `ins`, `umov` | `splat`, `extract_lane` |
| `and or xor not`, `shr` | unsigned | direct; `shr` on bytes shifts 16 bits and masks | direct | direct |
| `wrappingAdd`, `wrappingSubtract` | integers | `padd*`, `psub*` | `add`, `sub` | `add`, `sub` |
| `saturatingAdd`, `saturatingSubtract` | `U8x16`, `U16x8` | `paddus*`, `psubus*` | `uqadd`, `uqsub` | `add_sat_u`, `sub_sat_u` |
| `wrappingMultiply` | 16 and 32 bits | `pmullw`, `pmulld` | `mul` | `mul` |
| `min`, `max` | all | direct; `F32x4` needs a repair | direct | direct |
| `widenedLow`, `widenedHigh` | `U8x16`, `U16x8` | `punpck*` with zero | `ushll`, `ushll2` | `extend_low`, `extend_high` |
| `narrowed(high:)`, saturating | `U16x8`, `U32x4` | `pminu*`, then `packus*` | `uqxtn`, `uqxtn2` | `min_u`, then `narrow` |
| `shuffled(picks)` | `U8x16` | `paddusb`, then `pshufb` | `tbl` | `swizzle` |
| `lanesEqual`, `lanesBelow`, `choose` | all | compare, then and/or | compare, `bsl` | compare, `bitselect` |
| `+ - * /`, `squareRoot` | `F32x4` | direct | direct | direct |
| `asSigned`, `asUnsigned` | `U32x4`, `I32x4` | no instruction | no instruction | no instruction |
| `toFloats`, `toIntegers` | `I32x4`, `F32x4` | `cvtdq2ps`; `cvttps2dq` with a repair | `scvtf`, `fcvtzs` | `convert`, `trunc_sat` |

- **`shuffled`: a pick of 16 or more gives 0,** as on arm64 and WebAssembly. x64 needs one instruction more, which goes away when
  the picks are constants.
- **`narrowed` saturates from the full unsigned range.** x64 and WebAssembly read the wide lane as signed, so a lane of 32768
  or more would become 0. The `min` before it prevents that.
- **`toIntegers` saturates, and NaN gives 0.**
- **`asSigned` and `asUnsigned` keep the bits,** as a cast between `bits(64)` and a signed alias does. Colours go from bytes to
  `F32x4` and back through them.
- **A comparison gives a mask,** a type of its own for each lane width (`Mask8x16`, `Mask16x8`, `Mask32x4`), with `any()`, `all()` and
  `choose(a, other: b)`. `==` between two vectors is a `bool`: every lane is equal.
- **`scaledBy` is `a * b / 255` to nearest,** for bytes. The library writes it with the operations above:
  `t = a * b + 128`, then `(t + (t shr 8)) shr 8`. It fits 16 bits, and is exact for every pair of bytes (run). So the rounded shift
  that the UI plan asks for is not needed.
- **Nothing is fused or reordered.** `a * b + c` on `F32x4` rounds twice on every target.

### 4. A vector as a value

- `U8x16` and the others are the runtime's `__Vector128` (`IrKind.kindVector`) with a lane type in the checker. The IR,
  register allocation and spilling hold such values today, inside one function.
- **Across a call.** `E5900` refuses a vector that lives across one, because arm64's convention keeps only the low half of
  `d8` to `d15`. The allocator spills it there instead. On x64 the internal convention keeps `xmm6` to `xmm15`, saved whole.
  256-bit vectors stay refused.
- **Parameters and results** take the registers that floats take. `E3965` goes for these types, and
  stays for the runtime's own.
- **Preemption is safe today:** a stop saves every vector register whole, on x64 and arm64.
- **In a field, an element, a payload or a closure (S6)** a vector is two words held in place, the form a record of two words
  has. Loads do not ask for alignment, so no layout changes.

### 5. WebAssembly

A vector is a pair of 64-bit locals there, worked on a word at a time, and some operations, shuffles among them, have no form
(`wasmNoForm`). S1 makes it one `v128` local, adds the encoding of the vector instructions, and deletes the pair. That also serves
the runtime's own vectors. "Relaxed SIMD" is not used, since its results differ between engines.

### 6. The interpreter, and how it is known to be right

- **The table of the IR (`ops.tsv`) gives each operation one evaluator over lanes.** The machine model that runs the
  runtime's tests uses them. The interpreter panics on every vector operation today, and calls them from S2 on.
- **Every operation on bytes is tested on all 65,536 pairs,** natively, under the interpreter and on WebAssembly. Wider lanes get the
  edges of their range and random values.
- **`maxon fuzz` gets a lane, `vectors`:** a generated program computes with vectors and again with scalars, and compares.

### 7. Storage of narrow numbers

**An array packs only elements that fit in a byte; every other element takes 8 bytes.** 100,000,000 elements of
`int(0 to u16.max)` took 767 MB (run). `docs/LANGUAGE_REFERENCE.md`, "Storage", promises 2 bytes for them, 4 for `u32`, and less than
one byte for small ranges. The document is wrong today, whatever is ruled here.

S7 gives an array 2 and 4 bytes for an element, for signed ranges too, and 4 for `float32`. Such an array then has `readU16x8`,
`readU32x4`, `readI32x4` and `readF32x4`. Elements below a byte stay a byte, and the document says so.

A `float32` in a register can be computed as a double and rounded after each operation. That equals 32-bit
arithmetic for `+ - * /` and the square root (run), so the interpreter needs nothing new.

## Stage order

| Done | Stage | Rule it establishes | Waits on | Not beside |
|---|---|---|---|---|
| [ ] | S1 | Every 128-bit operation the runtime has works on every target, WebAssembly by its own vector instructions | | #792, J1, J2 |
| [ ] | S2 | A program holds a vector in a local, passes it, returns it, and keeps it across a call | S1 | |
| [ ] | S3 | One clause proves every vector access of a row, its end included | S2 | |
| [ ] | S4 | A row of bytes is blended by vectors, exactly as by scalars, and its cost is known | S3 | S5 |
| [ ] | S5 | Lanes of 32 bits, integer and float, give the same result on every target | S2 | S4 |
| [ ] | S6 | A vector lives wherever a `float` does | S2 | |
| [ ] | S7 | An array holds 16- and 32-bit numbers in 2 and 4 bytes, and vectors read them | S3, S5 | #792 |

S5 and S6 can run beside S3 if they do not touch the same files at once. The largest are S2 and S7.

## Stages

- **S1.** Section 5, and evaluators for the operations that lack one. No program can see it. Shown by: the runtime's vector
  tests on all targets; the vendored `wasmtime` running them; the corpus unchanged on x64 and arm64.
- **S2.** Sections 4 and 6 for `U8x16` and `U16x8`, with `of`, `splat`, `lane`, `and`, `or`, `xor`, `not`, `shr` and `==`; the check at the
  start on x64; the debugger's display of a vector; the fuzz lane. Shown by: a vector alive across a call, across `await`, and across
  a preemption in a tight loop; 20 vectors alive at once; recursion with vector parameters; each refused place with its
  diagnostic; `+` refused with a message that names the two methods.
- **S3.** Section 2. Shown by: `blendRow`'s accesses proven with no `try`; an unproven access refused, naming the comparison; an
  access one byte past the end; every tail length from 0 to 16; `--sanitize` over all of them.
- **S4.** The rest of section 3 for 8 and 16 bits, masks and `scaledBy`. Shown by: every operation on all pairs of bytes;
  `blendRow` against its scalar version; the time of a 4K frame in Maxon and in Rust, recorded in `docs/benchmarks.md`.
- **S5.** `U32x4`, `I32x4` and `F32x4`, and the way between them. Shown by: a gradient from bytes to `F32x4` and back; NaN, infinities, both zeros and denormals through every operation, the same bits on
  every target except the payload of a NaN; conversions at the edges of the range.
- **S6.** Fields, elements, payloads, closures and type arguments. `sizeof` is 16. Shown by: an array of `F32x4` that grows and is
  sorted; a record with a vector sent to a service; a `Map` whose values are vectors.
- **S7.** Section 7, and `float32`. `CFloat` becomes it. A release note with its `Fix:` if released code changes meaning. Shown by: the
  memory of each width; every operation of `Array` and `ArrayView` on each; the self compile time, since the compiler's own
  arrays shrink.

## Evidence

**Run for this plan** (x64-windows, on one machine):

- **One clause proves a row.** A function over `start` and `until`, in the shape of `blendRow`, reads and writes 64-bit words at `i`
  and `i + 8` of two arrays and slices the tail. It compiled with no `try` and gave the right bytes. A second program did four
  accesses, up to `i + 24`, under one `i + 32 <= dst.count()`. The compiler was a build of `main` at 375d7d9c42.
- **What vectors are worth.** One blend of 3840 × 2160 pixels, on one core:

  | Version | Time |
  |---|---|
  | Maxon, a byte at a time | 43 ms |
  | Rust, a byte at a time, kept from vectorising | 27 ms |
  | Rust, 128-bit intrinsics, the operations of section 3 | 4.2 ms |

  The two Rust versions gave the same bytes. The Maxon program used other pixels, so compare it only roughly.
- **`scaledBy` is exact** for every product from 0 to 65,025.
- **A double, rounded after each operation, equals `f32` arithmetic:** 200,000,000 pairs of random bits, denormals among them, no
  difference in `+ - * /` or the square root.
- **The storage of 16-bit elements,** as in section 7.

**Read in the code:** the runtime's vectors and their checks (`builtins_types.tsv`, `vectorcalls.maxon`, `ops.tsv`), the frames of
preemption, the unguarded `roundsd` (`x64.rules`), element storage (`layouts.maxon`), the WebAssembly lowering, the interpreter's
panics. The browser versions are from [caniuse](https://caniuse.com/wasm-simd) and
[Emscripten's documentation](https://emscripten.org/docs/porting/simd.html).

**Assumed, not verified:** the instructions of the arm64 and WebAssembly columns, which were written from memory; that spilling around calls costs
nothing in row loops, whose calls are inlined. No vector type of this plan has been built.

## Risks

- **A small function that is not inlined.** `over` returns through registers, but a call in a loop on arm64 spills every live
  vector. S4 measures it on arm64 as well.
- **S7 touches every operation of `Array`.** The storage of an element is decided in one place (`holding`), but the runtime's entries know
  a byte and a word. It is last because nothing of the renderer waits for it.
- **`readU8x16UpTo` is slower than a full read.** For a row of a few pixels it is most of the work, and glyphs are such rows. S4
  measures rows of 4, 8 and 16 pixels.
- **1.25 times Rust may be missed** by the register allocator alone. The number is a target, and S4 says what was reached.

## After this plan

1. 256-bit vectors for programs, by the function levels the runtime has for AVX2.
2. Fused multiply-add, as an operation of its own name.
3. Vectors for audio (#351): `float32` storage from S7, and control of denormals.
4. The library's own loops, such as sorting and parsing, where a measurement asks for it.
