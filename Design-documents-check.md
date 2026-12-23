# The gate holds every program that a document shows, and the documents are true of the compiler

STATUS: APPROVED 2026-12-23. `regions.md` is written anew, `emitted-code-roadmap.md` goes; the shift of two constants is #944; the claims of the home page wait for the maintainer.
REV: 1
BASE: 53b4bdc9, tree clean, 2026-12-23

For [#943](https://github.com/maxon-lang/maxon/issues/943).

## 1. The problem

The gate's step `samples` checks the ` ```maxon ` blocks of `docs/*.md`. It leaves out `README.md`, the site's hand-written pages, the
home page's snippets, and every block marked `fragment` or `error`. So a refused program is not held to the diagnostic that its text
names, a fragment is not held to anything, and prose is held by nobody. Examples that prove it:

- `printf 'b\na\n' | msort`, with `examples/msort.maxon`: expected the two lines in order, but it never ends. So does `maxgrep a`. The
  gate compiles the examples, and their tests give them files only.
- The blocks at `docs/LANGUAGE_REFERENCE.md:8349`, `:8392`, `:8419` and `:8439` name E3013, E3102, E2008 and E2026. They give E1002,
  since a `\n` within their strings became a line break.
- `docs/LANGUAGE_REFERENCE.md:4232` says that a float division by zero throws. `1.0 / 0.0` prints `inf`.

## 2a. Facts of the source

- The step: `tools/gate/suites/samples.maxon`; its focused trigger: `sampleDocumentsPrefix` in `tools/gate/check/focused.maxon:20`;
  a second reader, which runs the programs: `tools/gate/inputs/collect.maxon:102`.
- The examples are compiled by `tools/gate/suites/examples.maxon` (`exampleTrees`), for every target.
- `website/scripts/sync-docs.mjs` makes the reference pages. `website/src/pages/index.astro` holds three snippets as template strings.
  `examples.astro` and `TourStep.astro` read `examples/*.maxon`.
- A splitter of `// --- file:` lines exists: `tools/gate/inputs/source.maxon:77`.
- `maxon fmt` formats a fence tagged `maxon` alone, and leaves `fragment`, `error` and a comment as written.
- A statement at column 0 within a function is E2010, so a block that goes into surroundings takes the indent of its place.

## 2b. What is measured

661 Maxon blocks are in `docs/`, `docs/internals/`, `README.md`, `CONTRIBUTING.md`, the extension's `README.md` and the hand-written pages.

| Blocks | Count | Compiled alone |
|---|---|---|
| programs | 543 | 541 compile; the 2 that fail are unmarked fragments of `README.md` (E2004, E2010) |
| marked `fragment` | 83 | 20 compile; 63 need surroundings (E2010, E2004, E3004, E3011 mostly) |
| marked `error` | 35 | all are refused; about two thirds give another code than their text names, mostly as statements outside a function |

## 3. The approach

**Which documents.** Every tracked `.md` and `.mdx` file but those in one table of exclusions, each with its reason: the spec files and
the test corpora, the blog, and pages that `sync-docs` writes, which say so in a line of their front matter. One predicate serves the
step, the focused gate's trigger and its list.

**The marks.**

- ` ```maxon `: a program, a file of declarations or a file of tests.
- ` ```maxon fragment `: not a whole program. Surroundings stand directly above it, in a comment that neither GitHub nor the site shows:
  a line `<!-- within:`, lines of Maxon of which exactly one is `...` (the place of the block, whose indent the block takes), and a
  line `-->`. A `// --- file: <path>` line starts a file of a project. A fragment with no surroundings is refused.
- ` ```maxon error `: refused by the compiler. Each refusal is stated in the block, as a comment `// E3102: use of moved value` on its line
  or on the line above; the words are a prefix of the compiler's message, and may be left out. The stated and the reported refusals
  are the same, by line, code and words. It may have surroundings.
- A line of code within a comment that ends in such a comment, `// open(70000) // E3005`, is checked a second time as code.
- ` ```stdout ` belongs to the program before it, which is built and run, and whose output is compared.
- A failure names the document's own line.

**The site's own pages.** `MaxonCode.astro` takes a file and a region of it, not text, and fails the build when either is missing. The
home page's three snippets become programs in `website/src/snippets/`, which the step of the examples compiles. `TourStep.astro` also
takes the text that its first line begins with, so an edit that moves the lines fails the build.

**The examples.** The tests of `msort` and `maxgrep` give each of them standard input too.

**Refused:** a list of the documents to check; codes on the fence (a second copy that the reader does not see, blind to the line); hidden
lines in a block, which GitHub shows; a fence that names a file of surroundings; a gate that parses `.astro`; an exemption for old files.

## 4. Files

- **Landing 1:** `tools/gate/suites/`, `tools/gate/check/focused.*`, `tools/gate/inputs/`, `website/scripts/sync-docs.mjs`,
  `website/src/{components,pages,snippets}`, `examples/`, the marked blocks of `docs/*.md`, `README.md`, `docs/COMPILER.md`
  ("The samples of the documents"), `maxon-bin/AGENTS.md`, `website/MAINTAINING.md`.
- **Landing 2:** the prose of the documents and pages in section 7, `maxon help lsp`, and the generated files.

## 5. Obligations

`gate generate` and `sync-docs` after the documents change; `docs/COMPILER.md` describes the marks. No language change, no new code, no
change of `runtime/`.

## 6. Acceptance

- Module tests in `tools/gate/suites/samples.maxtest`, each red today since the step reads none of it: a fragment in its surroundings
  passes, and one with none is refused; an error block passes with its code, and fails with another code, line or word; a
  commented-out refusal that compiles fails; a `stdout` block that differs fails; a page that `sync-docs` writes is skipped, and
  `README.md` and an `.mdx` page are read.
- `gate check`'s step `samples` passes over every document, and takes no more than 30 s.
- The tests of `msort` and `maxgrep` over standard input end, and give the sorted and the matching lines.
- `sync-docs --check`, `astro check` and the site's build pass.

## 7. Staging: two landings, the maintainer's order

1. The check, with every program mended. It is one commit, since the step is red until the blocks are mended.
2. The prose, the missing explanations and the texts below.

**Texts that contradict each other, settled by the specs:**

- *Arithmetic* has no alias of its own. Its result is of the type of the place that it goes to, and is checked against that range;
  elsewhere it is an unnamed range (a `var`, a constant and a closure with no `returns` keep the operands' nearest shared alias where it
  holds the result). Two unrelated aliases in one operator are E3005. `LANGUAGE_REFERENCE.md:964` says otherwise and is mended
  (`specs/nominal-typealias.md`, "Arithmetic").
- *`shl` that moves bits out* fails with `overflow` over a quantity, drops them over a `bits(n)` pattern, and drops them between two
  constants, which fold in 64 bits. `LANGUAGE_REFERENCE.md:4300` is mended (`specs/bitwise-operators.md`, `specs/fold-constants.md`).

## 8. Open questions

1. `docs/BNF_SYNTAX.md` is written anew from `maxon-bin/syntax/Maxon.g4`.
2. What becomes of `docs/regions.md`, a finished plan, and of `docs/emitted-code-roadmap.md`.
3. Claims of the home page that no measurement holds.
4. Whether a shift of two constants that loses bits is refused, a change of the language and a task of its own.

## 9. Amendments

