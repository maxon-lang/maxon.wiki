# SIMD in the language: compute with 16 bytes at once

STATUS: approved, not started. The maintainer ruled on 2026-12-24.

Feature issue: [#1023](https://github.com/maxon-lang/maxon/issues/1023) · Priority: P2

**New to SIMD?** Read "SIMD in short" and section 1. They need no background. **Building a stage?** The rest is for you, and the
processor instructions are in a table at the end.

Read against `origin/main` at 5ee9c2f587. Line and file names are that commit's.

## SIMD in short

A processor normally adds two numbers at a time. It also has wide registers that hold several small numbers side by side,
and instructions that work on all of them at once. That is SIMD: single instruction, multiple data.

```text
one at a time:    10 + 1 = 11     then  20 + 1 = 21     then  30 + 1 = 31   ...

all at once:      [ 10 | 20 | 30 | 40 | ... 16 numbers ]
                + [  1 |  1 |  1 |  1 | ...            ]
                = [ 11 | 21 | 31 | 41 | ...            ]   one instruction
```

It pays off where the same small calculation runs over much data: pixels, sound, searching text. In our test, blending one 4K
image took 27 ms a byte at a time and 4.2 ms with SIMD, both in Rust. The same byte-at-a-time work takes about 43 ms in Maxon
today.

**The words this page uses:**

| Word | Meaning |
|---|---|
| vector | several numbers of one type held side by side as one value. Here it is always 16 bytes (128 bits). |
| lane | one of the places in a vector. A vector of 16 bytes has 16 lanes. |
| scalar | ordinary code, one number at a time |
| `U8x16` | a vector type: `U` for unsigned, 8 bits in each lane, 16 lanes. So `I32x4` is four signed 32-bit integers, and `F32x4` is four 32-bit floats. |
| wrap | when a sum is too big for its lane, start again from 0: in a byte, 250 + 10 gives 4 |
| saturate | when a sum is too big for its lane, stop at the largest value: in a byte, 250 + 10 gives 255 |
| widen, narrow | move numbers into bigger lanes, so that a product fits, and back again |
| shuffle | build a vector by picking lanes of another, in any order |
| mask | the answer of a comparison: yes or no for each lane |
| tail | what is left at the end of a row when its length is no multiple of 16 |

## Goal

A program blends a row of pixels 16 bytes at a time. It writes no `try` and no unsafe code, and gets the same bytes on
every target.

- **Done when:** `blendRow` of section 1 compiles as written; it gives the same bytes as the scalar version on
  x64, arm64, WebAssembly and under the interpreter; a 4K image takes at most 1.25 times what the same loop takes in Rust with
  SIMD; and `docs/` describe the types.
- **Not the goal:** vectors longer than 16 bytes, turning an ordinary loop into SIMD by itself, fused multiply-add, or a
  library of mathematics over vectors.
- **Between two designs that both satisfy a stage, take** the one whose result is the same on every target, then the faster.

## Rulings

All seven were ruled by the maintainer on 2026-12-24.

| # | Question | Ruling |
|---|---|---|
| 1 | How is a vector type written? | **A fixed set of built-in types:** `U8x16`, `U16x8`, `U32x4`, `I32x4`, `F32x4`. The other form, `Vector with 16 Byte`, reads like `FixedArray with 16 Byte` but promises combinations that no processor has. A type is added with its first user. |
| 2 | Maxon's `+` never wraps. A processor's sum of lanes does, or saturates. What does `+` mean on integer lanes? | **Nothing: it is refused.** The program says which it wants, `wrappingAdd` or `saturatingAdd`. Operators stay where they cannot surprise: `and`, `or`, `xor`, `not` and `shr` on unsigned lanes, and `+ - * /` on `F32x4`, which follow IEEE 754 as `float` does. |
| 3 | Where may a vector be kept? | **Anywhere a `float` may.** It is a value of 16 bytes with nothing to free. S2 allows locals, parameters and results. S6 allows the rest: fields, arrays, closures. |
| 4 | Older x64 processors lack some SIMD instructions. What may a program assume? | **SSSE3 and SSE4.1** (the level called x86-64-v2). `floor`, `ceil` and `round` already compile to an SSE4.1 instruction with no test. A program that uses vectors checks once at its start, and says what is missing. |
| 5 | Browsers run SIMD from Chrome 91, Firefox 89 and Safari 16.4. The plan of `wasm32-js` promised Chrome 85, Firefox 79 and Safari 15. | **Raise its minimum to the newer set.** A browser checks a whole WebAssembly module before it runs, so a program cannot test and fall back. The alternative was to raise it only for programs that use vectors, at the price of compiling vectors in two ways. |
| 6 | Every `float` is 64 bits. How is a 32-bit float written? | **A new primitive, `float32`.** An alias such as `float(f32.min to f32.max)` is a 64-bit float with a range check, and storing it in 32 bits would silently drop digits. `as` converts to `float32` and rounds. |
| 7 | Must the UI wait for S6 and S7? | **No, for S1 to S5.** The renderer uses nothing of S6 and S7. The UI and its stages U1 and U7 wait for S4 and S5, which wait for the rest. |

## Design

### 1. What it looks like

**The task: draw a half-transparent picture over another.** A pixel is four bytes: red, green, blue, and alpha, which says how solid it
is (0 is clear, 255 is solid). Each byte of the result is

```text
result = above + below * (255 - alpha of above) / 255
```

The colours of `above` are already multiplied by its alpha, which is usual for pictures ("premultiplied"). With 60 above, 200 below
and an alpha of 128: 200 × 127 / 255 is 100 to the nearest whole number, and the result is 160.

**One vector holds four pixels,** so this function does the formula for 16 bytes at once:

```maxon
function over(above U8x16, below U8x16, alphas U8x16) returns U8x16
	return above.saturatingAdd(below.scaledBy(not above.shuffled(alphas)))
end 'over'
```

From the inside out:

| Step | What it gives |
|---|---|
| `above.shuffled(alphas)` | each pixel's alpha, copied to all four bytes of that pixel: `A A A A`, `B B B B`, … |
| `not` … | 255 − alpha, in every lane |
| `below.scaledBy(` … `)` | `below * that / 255`, to the nearest whole number |
| `above.saturatingAdd(` … `)` | the sum, which stops at 255 |

**The row** goes through it 16 bytes at a time, and then once more for the tail:

```maxon
function blendRow(mutates dst ByteArray, src ByteArray, start Count, until Count) requires start <= until and until <= dst.count() and until <= src.count()
	// In each group of four, the place of that pixel's alpha.
	let alphas = U8x16.of(3, 3, 3, 3, 7, 7, 7, 7, 11, 11, 11, 11, 15, 15, 15, 15)
	var i = start
	while i + 16 <= until requires i <= until 'pixels'
		dst.writeU8x16(i, value: over(src.readU8x16(i), below: dst.readU8x16(i), alphas: alphas))
		i = i + 16
	end 'pixels'
	// The tail: fewer than 16 bytes, and none past `until` is touched.
	let last = over(src.readU8x16UpTo(i, end: until), below: dst.readU8x16UpTo(i, end: until), alphas: alphas)
	dst.writeU8x16UpTo(i, end: until, value: last)
end 'blendRow'
```

### 2. One bounds proof for a row

**Reading 16 bytes must not run past the end of an array.** A test at each read would cost time. Instead the function states once, in its
`requires` line, that the row lies inside both arrays. The compiler proves every read and write from that, so none needs a
test or a `try`.

- **The end of a row is `readU8x16UpTo(at, end: e)`.** It reads the bytes from `at` up to `e`, at most 16, and fills the other lanes with
  zeros. `writeU8x16UpTo` writes the same bytes and no others.
- **The caller proves the `requires` line,** with one `if` for each row where nothing else does.
- **In the compiler,** reading and writing a vector are rows of `builtins_functions.tsv`, as `readWord64` is. Each has a checked form that
  throws, and a proven twin that is one instruction. A full read says `requires=room width=16`. `UpTo` needs
  `at <= e <= count()`, which is the requirement `range` that `slice` has already.
- **None of #377, #441 or #442 is needed.** The range analysis of today proves the loop and the tail (run, see Evidence).

### 3. The operations

| Operation | What it does | Example | On |
|---|---|---|---|
| `of(…)`, `splat(n)` | make a vector from its lanes, or with `n` in every lane | `U8x16.splat(7)` is sixteen 7s | all |
| `lane(n)` | read one lane | | all |
| `and or xor not`, `shr` | the same as on single numbers, in each lane | `not` of 128 is 127 in a byte | unsigned |
| `wrappingAdd`, `wrappingSubtract` | add or subtract, starting again at 0 | 250 + 10 gives 4 | integers |
| `saturatingAdd`, `saturatingSubtract` | add or subtract, stopping at the end | 250 + 10 gives 255; 3 − 10 gives 0 | `U8x16`, `U16x8` |
| `wrappingMultiply` | multiply, keeping what fits in the lane | 300 × 300 in 16 bits gives 24464 | 16 and 32 bits |
| `scaledBy(b)` | `a * b / 255`, to the nearest whole number | 200 by 127 gives 100 | `U8x16` |
| `min`, `max` | the smaller or the larger, in each lane | | all |
| `widenedLow`, `widenedHigh` | the first or the last half of the lanes, in lanes twice as wide | 16 bytes give two vectors of eight 16-bit numbers | `U8x16`, `U16x8` |
| `a.narrowed(high: b)` | the way back: `a` then `b` in lanes half as wide, saturating | 300 gives 255 | `U16x8`, `U32x4` |
| `shuffled(picks)` | lane `n` of the result is the lane that `picks` names at `n` | `10 20 30 40 …` with picks `3 3 0 …` gives `40 40 10 …` | `U8x16` |
| `lanesEqual`, `lanesBelow` | compare lane by lane, giving a mask | | all |
| `mask.choose(a, other: b)` | `a` where the mask says yes, `b` where it says no | an `if` for each lane | all |
| `+ - * /`, `squareRoot` | arithmetic on floats | | `F32x4` |
| `asSigned`, `asUnsigned` | the same bits, read as signed or unsigned | | `U32x4`, `I32x4` |
| `toFloats`, `toIntegers` | convert each lane; a fraction is cut off | 2.9 gives 2 | `I32x4`, `F32x4` |

**Every operation gives the same answer on every processor.** Processors differ at the edges. There the language picks one answer, and
the compiler adds an instruction where a processor gives another:

- **`shuffled`: a pick of 16 or more gives 0,** as on arm64 and WebAssembly. x64 needs one instruction more, which goes away when
  the picks are constants.
- **`narrowed` treats the wide lane as unsigned.** x64 and WebAssembly read it as signed, so a lane of 32768
  or more would become 0. A `min` before it prevents that.
- **`toIntegers` saturates, and NaN gives 0.**
- **Nothing is fused or reordered.** `a * b + c` on `F32x4` rounds twice on every target.

More on three of them:

- **A mask** is a type of its own for each lane width (`Mask8x16`, `Mask16x8`, `Mask32x4`), with `any()`, `all()` and `choose`.
  `==` between two vectors is a plain `bool`: every lane is equal.
- **`scaledBy`** is written in the library with the other operations: `t = a * b + 128`, then `(t + (t shr 8)) shr 8`. That avoids a
  division, fits 16 bits, and is exact for every pair of bytes (run). So the rounded shift that the UI plan first asked for is not needed.
- **`asSigned` and `asUnsigned`** work as a cast between `bits(64)` and a signed alias does. Colours go from bytes to
  `F32x4` and back through them.

### 4. A vector as a value

**A vector is an ordinary value.** It can be kept in a variable, passed and returned, with nothing to allocate or free. The work is in the
compiler, whose own runtime uses vectors today, but only inside one function.

- `U8x16` and the others are the runtime's `__Vector128` (`IrKind.kindVector`) with a lane type in the checker. The IR,
  register allocation and spilling hold such values already.
- **Across a call.** A function that is called may use the same registers, so the value has to be kept somewhere. `E5900` refuses a vector that lives across one, because arm64's convention keeps only the low half of
  `d8` to `d15`. The allocator spills it there instead. On x64 the internal convention keeps `xmm6` to `xmm15`, saved whole.
  256-bit vectors stay refused.
- **Parameters and results** take the registers that floats take. `E3965` goes for these types, and
  stays for the runtime's own.
- **Being interrupted by the scheduler is safe today:** a stop saves every vector register whole, on x64 and arm64.
- **In a field, an element, a payload or a closure (S6)** a vector is two words held in place, the form a record of two words
  has. Loads do not ask for alignment, so no layout changes.

### 5. WebAssembly

**WebAssembly has SIMD instructions, and the compiler does not use them yet.** A vector is a pair of 64-bit locals there, worked on a word at a time, and some operations, shuffles among them, have no form
(`wasmNoForm`). S1 makes it one `v128` local, adds the encoding of the vector instructions, and deletes the pair. That also serves
the runtime's own vectors. "Relaxed SIMD" is not used, since its results differ between engines.

### 6. The interpreter, and how it is known to be right

**Each operation has one written definition, and every way of running a program is compared with it.**

- **The table of the IR (`ops.tsv`) gives each operation one evaluator over lanes,** the definition. The machine model that runs the
  runtime's tests uses them. The interpreter panics on every vector operation today, and calls them from S2 on.
- **Every operation on bytes is tested on all 65,536 pairs,** natively, under the interpreter and on WebAssembly. Wider lanes get the
  edges of their range and random values.
- **`maxon fuzz` gets a lane, `vectors`:** a generated program computes with vectors and again with scalars, and compares.

### 7. Storage of narrow numbers

**A vector reads numbers that lie packed in memory,** and Maxon packs only bytes. An array of 16-bit numbers cannot be read as `U16x8`
today, since each number takes 8 bytes.

An array packs elements that fit in a byte; every other element takes 8 bytes. 100,000,000 elements of
`int(0 to u16.max)` took 767 MB (run). `docs/LANGUAGE_REFERENCE.md`, "Storage", promises 2 bytes for them, 4 for `u32`, and less than
one byte for small ranges. The document is wrong today, whatever is ruled here.

S7 gives an array 2 and 4 bytes for an element, for signed ranges too, and 4 for `float32`. Such an array then has `readU16x8`,
`readU32x4`, `readI32x4` and `readF32x4`. Elements below a byte stay a byte, and the document says so.

A `float32` in a register can be computed as a double and rounded after each operation. That equals 32-bit
arithmetic for `+ - * /` and the square root (run), so the interpreter needs nothing new.

## Stage order

**In plain words:** S1 readies the compiler, and no program sees it. S2 to S4 bring vectors of bytes, up to the blend of section 1. S5 adds 32-bit
numbers and floats, for colour gradients. The UI can start then. S6 lets vectors be stored anywhere, and S7 makes arrays of small
numbers compact.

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
  | Rust, a byte at a time, with the compiler kept from using SIMD | 27 ms |
  | Rust with SIMD, the operations of section 3 | 4.2 ms |

  The two Rust versions gave the same bytes. The Maxon program used other pixels, so compare it only roughly.
- **`scaledBy` is exact** for every product from 0 to 65,025.
- **A double, rounded after each operation, equals `f32` arithmetic:** 200,000,000 pairs of random bits, denormals among them, no
  difference in `+ - * /` or the square root.
- **The storage of 16-bit elements,** as in section 7.

**Read in the code:** the runtime's vectors and their checks (`builtins_types.tsv`, `vectorcalls.maxon`, `ops.tsv`), the frames of
preemption, the unguarded `roundsd` (`x64.rules`), element storage (`layouts.maxon`), the WebAssembly lowering, the interpreter's
panics. The browser versions are from [caniuse](https://caniuse.com/wasm-simd) and
[Emscripten's documentation](https://emscripten.org/docs/porting/simd.html).

**Assumed, not verified:** the instructions in the arm64 and WebAssembly columns of the last table, which were written from memory; that spilling around calls costs
nothing in row loops, whose calls are inlined. No vector type of this plan has been built.

## Risks

- **A small function that is not inlined.** `over` returns through registers, but a call in a loop on arm64 writes every live
  vector to memory and reads it back. S4 measures it on arm64 as well.
- **S7 touches every operation of `Array`.** The storage of an element is decided in one place (`holding`), but the runtime's entries know
  a byte and a word. It is last because nothing of the renderer waits for it.
- **`readU8x16UpTo` is slower than a full read.** For a row of a few pixels it is most of the work, and the letters of a text are such rows. S4
  measures rows of 4, 8 and 16 pixels.
- **1.25 times Rust may be missed** by how the compiler assigns registers alone. The number is a target, and S4 says what was reached.

## After this plan

1. 256-bit vectors for programs, by the function levels the runtime has for AVX2.
2. Fused multiply-add, which computes `a * b + c` with one rounding, as an operation of its own name.
3. Vectors for audio (#351): `float32` storage from S7, and control of denormals, which are floats so small that some processors slow down on them.
4. The library's own loops, such as sorting and parsing, where a measurement asks for it.

## For implementers: the instructions

What each operation of section 3 becomes. `scaledBy` has no row: the library writes it with the others.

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
