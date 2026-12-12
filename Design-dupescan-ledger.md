# The gate gains a dupescan step and its ledger (task 1 of #460)
STATUS: APPROVED 2026-12-05 (REV 2)
REV:    2
BASE:   b6415a8aa, tree clean, 2026-12-05

## 1. The problem

No one place owns "this duplicate is known". `maxon dupescan maxon-bin runtime stdlib tools` reports ~2200 groups, and each
change scans by hand with no record and no gate. #460's plan: one gate step and one ledger, which the per-area folds then drain.

Proof it is fixed:
- the gate is green at today's counts;
- a planted copy in an area makes the step fail and name the group;
- the gate's own tests cover an exceeded ceiling, an audited area's unexplained group, a row with no reason, and a group
  explained by a row.

## 2a. Source facts

- **The command** is in `maxon-bin/driver/dupescan.maxon`, and the scanner is the module `maxon-bin/dupescan/`.
  - Flags: `--json`, `--min-tokens` (default 50), `--similarity` (default 80), `--include-generated`.
  - Exit 0 whatever it found; 1 for an unreadable path or a named file that does not lex; 2 for usage.
- **The `--json` shape** (`dupescanJson`): the root holds `files`, `skipped` and `groups`.
  - A group holds `tokens`, `similarity`, `places` and `substitutions`.
  - A place holds `file`, `firstLine`, `lastLine`, `scope`, `similarity`, `textSimilarity`, `extraLines` and `missingLines`.
  - `maxon-bin/driver/dupescan.maxtest` reads it with the stdlib `Json`, and the gate can do the same.
- **`file`** is the walk's path relative to the working directory, with the native separator.
  - The file list is sorted on those native strings (`driver/fmt.maxon`, collectSourceFilesOf), and corpus order, the first
    place and group ties follow it.
- **`scope`** is computed from tokens alone (`dupescan/scopes.maxon`): a stack of names opened by declaration keywords and
  closed by `end '<label>'`, joined with `.`. It names the declaration at the place's first line. It is wrong in five ways
  (section 8): interface requirements, keywords used as names, character literals, tests named by a Label, and extension
  targets.
- **Left out of the scan:**
  - below a root, the shared predicate `project.isLeftOutDirectory` (dot directories, `bin`, `obj`, `.maxonignore`);
  - `*_gen.maxon`.
  - `tests/`, `specs/`, `vendor/`, `bench/` and `examples/` are outside the four roots, so they are never walked.
- **Groups** come out in a deterministic order: by saving, then by corpus position. One group's places can share a (file, scope).
- **Gate steps:**
  - A step is a `Work` member and a `Step.make(name, lane, work)` in `Suite.steps()`, with an arm of `perform`
    (`tools/gate/suites/suites.maxon`).
  - It throws `sys.fail(text)` on failure. Timing is printed by `Times.ended`.
  - It runs the tree's compiler (`Suite.compiler`), never the seed, with `Suite.env`.
  - `sys.ran(...).standardOutput` gives stdout alone, and a stream is capped at 16 MiB.
- **The focused gate** (`tools/gate/check/focused.maxon` `ruleOf`) has `Rule.always`, `when(Trigger)` and `none`.
  - A Trigger is an OR of matches: `prefixed` and `suffixed`.
  - No match ANDs a prefix with a suffix, so "a `.maxon` or `.maxtest` file under these trees" needs one.
  - `focused.maxtest` pins the always-run list and that every rule names a step.
- **Pins:** the gate has no pins directory. Each pin sits beside what it pins (`specs/passed.txt`,
  `maxon-bin/driver/skips.tsv`, `tools/scripts/seed-tag`, `docs/self-compile-times.md`).
  - A file under `tools/gate/` changes the gate's fingerprint, so the gate rebuilds.
  - A change under `tools/gate/` forces a landing to tier iii (`land/tier.maxon`).
  - A landing's rebase resolves a file by hand unless `resolutionOf` names it.
- **The rule texts** that point at a manual scan are `maxon-bin/AGENTS.md` ("No duplicated logic"), the `land` skill (step 1)
  and the `code-review` skill ("Start with the scanner").

## 2b. Spec surface

None. This is the gate's own behaviour: its `.maxtest` files, and the scanner's `dupescan.maxtest` if the scanner changes.

## 3. The approach

- **A gate module `tools/gate/dupes/`** and one step, "duplication ledger", in the checks lane:
  - it runs `<tree compiler> dupescan --json maxon-bin runtime stdlib tools` from the repository root;
  - it parses the JSON with the stdlib `Json` and assigns every group to an area;
  - it checks each area against its ledger file and throws one failure that lists every violation.
- **Areas** are one ordered table in the module: name and directory prefixes. In order:
  - `convert`: `tools/convert`;
  - `scripts`: `tools/scripts`, `tools/benchrun`, `tools/envrun`, `tools/fuzzshards`, `tools/sampler`;
  - `backend-opt`, `ir-interp`, `check`;
  - `maxon-bin`: the rest of `maxon-bin/`;
  - `stdlib`, `gen` (`tools/gen`), `runtime`, `gate` (`tools/gate`);
  - `cross-maxon-bin`, `cross-tree`.
  - A group belongs to the one area that holds all of its places. A group spanning `maxon-bin` areas goes to
    `cross-maxon-bin`, and one spanning areas otherwise to `cross-tree`.
  - **Never a fallback:** a place under no area's prefix fails the step, naming the file and the table to extend (a new
    `tools/<dir>` today).
  - `maxon-bin/Main.maxon`, `Testing/` and `mxdbg/` belong to `maxon-bin`. The twelve files map to #460's tasks 2-12, and task
    12 owns both cross files.
- **Ledger files** live in `tools/dupes/`, one `<area>.txt` each.
  - They sit outside `tools/gate/`, so a fold's ceiling change neither rebuilds the gate nor forces tier iii. No two audit
    tasks share a file.
  - Format: a header line, either `ceiling N` or `audited`.
  - Then rows separated by blank lines. A row is a `reason <text>` line followed by its place lines `<file>\t<scope>`, sorted.
  - A row is never keyed by line numbers.
- **Checks** (the ledger is exact):
  - **Ceiling area:** it fails when its count differs from N, above or below. The failure names the area and the number to
    write, so a fold that is never followed by a lower N cannot leave room for new duplication.
  - **Audited area:** rows and groups match one to one. A group is explained only when its (file, scope) multiset equals one
    row's. A group with no row fails, and so does a row that matches no group (stale). Each failure prints the row as it
    should now read.
  - **Every area:** a row with no reason fails, and so does a malformed line.
  - Paths in rows and in the comparison use `/`.
- **Ceilings** are seeded with today's counts, measured by the step itself on the landed tree.
- **Focused gate:** a new Match kind, a prefix AND a suffix. The rule is "a `.maxon` or `.maxtest` file under `maxon-bin/`,
  `runtime/`, `stdlib/` or `tools/` changed, a `.maxonignore` under those four roots (it changes what is scanned), or a file
  under `tools/dupes/`". The CI full gate runs it always.
- **Rules reworded:** `maxon-bin/AGENTS.md`, the `land` skill and the `code-review` skill point at the step and its ledger
  in place of "run dupescan by hand". The step's area report names the groups a change took part in.

**The scanner's scopes come from the parser (ruled 2026-12-05).** The token walk in `scopes.maxon` is deleted.
- **The table.** Each file is parsed as it enters the corpus, with `project`'s recovering parse
  (`syntax.parseModuleFiles(..., recovers: true)`). The corpus keeps one flat table per file of every declaration with a body:
  its start offset, the end of its `end` label (`endRef`), and its shown name.
- **Shown names:**
  - a function or method: its name;
  - a test: `test '<name>'`, whether the name lexes as a Label or as a TestName;
  - a type, union, enum, interface or service: its name;
  - an extension: `extension <target as written, whitespace collapsed>`.
- **Interface requirements** have no body and open no scope.
- **A place's scope** is the chain of declarations open at the end of its first line, outermost first, joined by `.`, and
  `""` at the top level.
- **Broken code:** a declaration the parse abandoned opens no scope, and its places take the enclosing one.
- **Paths:** `Corpus.add` stores each path with `/`, the one place it is normalized, and the corpus sorts on it. So the text
  report, the JSON and the ledger read the same paths and order on every host, and the gate does no normalization.
- **Checked before building on it:**
  - a recovered parse keeps `endRef` on the declarations it does not abandon;
  - the corpus's lenient lex accepts no file the parser's lex rejects outright;
  - parsing every scanned file keeps the scan fast enough for a gate step (its cost goes in the report).

**Alternatives rejected:**
- **One ledger file:** every audit task would share it, and the plan forbids that.
- **Ledgers under `tools/gate/`:** every ceiling change would rebuild the gate and force tier iii.
- **Line-number rows:** they break on any edit above them, and #460 rules them out.
- **A subset-matching row** (a group explained when its pairs sit within a row's): one broad row would hide any new group
  among its scopes.
- **The seed runs the scan:** it is frozen at an older scanner, and the ASSIGN says the tree's compiler.

## 4. Blast radius

- **New:**
  - `tools/gate/dupes/dupes.maxon` and `dupes.maxtest`;
  - twelve files under `tools/dupes/`.
- **Edited:**
  - `tools/gate/suites/suites.maxon` and `steps.maxon` (Work, Step, perform, name);
  - `tools/gate/check/focused.maxon` and `focused.maxtest` (the rule and the new Match);
  - `maxon-bin/AGENTS.md`, `.claude/skills/land/SKILL.md` and `.claude/skills/code-review/SKILL.md`;
  - `docs/COMPILER.md`, where the gate's steps are listed (it owns the gate's docs);
  - `tools/gate/README.md`, its module table.
- **The scanner:** `maxon-bin/dupescan/scopes.maxon`, `corpus.maxon` and `dupescan.maxtest`, the corpus's path handling in
  `maxon-bin/driver/dupescan.maxon`, and the dupescan section of `docs/CLI_REFERENCE.md`.
- **Two implementers on disjoint files:** the scanner (`maxon-bin/dupescan`, `driver/dupescan.maxon`, CLI_REFERENCE) and the
  gate (`tools/gate/dupes`, suites, focused, `tools/dupes`, the three rule texts). The gate's ceilings are seeded after the
  scanner change is in the tree and the compiler is rebuilt.

## 5. Obligations

- The gate is built by the seed, so `tools/gate/dupes` uses only what the seed compiles. Does the seed compile a program using
  stdlib `Json`? To be shown by the first gate build.
- No `*_gen` files and no diagnostics.
- The scanner change lands in `maxon-bin/`: a self-compile row is taken and a WATCH is read.
- Docs: `docs/COMPILER.md` (gate steps) and `docs/CLI_REFERENCE.md` (dupescan's scope and paths); the site is synced.

## 6. Acceptance

- **`tools/gate/dupes/dupes.maxtest`** feeds a small JSON text and ledger texts to the checker. Cases:
  - a ceiling area over its ceiling fails, naming the area and the number to write;
  - under its ceiling it fails the same way; at its ceiling it passes;
  - an audited area with an unexplained group fails, naming the group's places and the row to add;
  - a group whose (file, scope) multiset equals a row's passes;
  - a group that is a strict subset of a row fails;
  - a stale row, one that matches no group, fails;
  - a row with no reason fails;
  - a malformed header fails;
  - the areas: a group in `maxon-bin/check` only goes to `check`, one in `check` and `ir` to `cross-maxon-bin`, and one in
    `stdlib` and `tools/gate` to `cross-tree`;
  - a place in no area fails, naming the file.
  - All of these are red today because the module does not exist; the red run is against a stub that throws.
- **`tools/gate/check/focused.maxtest`:**
  - "the rules choose by the paths" gains the step's positive cases (a `.maxon` under `stdlib/`, a `.maxonignore` under
    `tools/`, a ledger file) and negative ones (a `.md` under `maxon-bin`, a `.maxon` under `tests/`);
  - "every rule names a step" covers the new name.
- **By hand:** the step on the tree is green at the seeded ceilings. A planted copy of a ~60-token function in
  `tools/gate/check` fails the step, naming `gate`, and is then removed.
- **`maxon-bin/dupescan/dupescan.maxtest`**, one case each, red on today's scanner unless noted:
  - a function after an interface's requirements;
  - parameters named `extension` and `service`;
  - a `'\n'` literal;
  - `test 'codegen'`;
  - `extension Array with X`;
  - a method in a type (`T.m`; green today, kept as the baseline);
  - a syntax error in one function, with its neighbours keeping their scopes;
  - adding each of these tokens earlier in a file leaves a later place's scope unchanged;
  - a backslash path is reported with `/`.

## 7. Staging

ONE landing.

## 8. Open questions

None. REV 2 makes the changes the approval asked for.

## 9. Amendments

- 2026-12-05: scopes from the parser and paths stored with `/` in the corpus, by ruling. The token walk is deleted, and the
  gate does no path normalization.
- 2026-12-05, REV 2, by the approval's required changes:
  - the ledger is exact: a ceiling fails above and below, and an audited area matches rows to groups one to one, with stale
    rows failing;
  - area assignment never falls back;
  - the focused trigger includes `.maxonignore`;
  - the acceptance cases are added to match;
  - subset matching is moved to the rejected alternatives.
- 2026-12-05, by ruling: the scanner parses each file with every `#if` branch kept (`syntax.parseEveryBranch`, the formatter's directive resolution and the recovering parse), so per-target copies are scoped by their own declarations, and the scanner names no target. A declaration written in two branches is two table entries.
- Note on check 2: the lenient lex accepts layout the strict lex refuses (trailing whitespace, loose comment spacing). Such a file is neither skipped nor a crash: its parse fails and it stays in the corpus with scope `"`" everywhere, and the formatter gate keeps such a file off main.
- Implementation notes: the parser's synthesized declarations (a union's case enum, a type's message union) open no scope; a bare `end` closes at its first `end` token at the declaration's depth; a place starting on a declaration's own `end` line is outside it. The step also fails on a missing ledger, a stray file in `tools/dupes/`, a file the scanner skipped, and rows unsorted or not separated by one blank line. The scan costs ~6.4 s against ~5.9 s before.
- 2026-12-07, by ruling ([#491](https://github.com/maxon-lang/maxon/issues/491) ruling 13, applied in [#460](https://github.com/maxon-lang/maxon/issues/460) task 10): the alike rule applies per statement, and only a differing callee or a differing label makes aligned statements unlike. Compared constants and enum members stay alike: two places that differ only in a constant are what the audit folds (x64 and arm64 twins differing in an opcode constant). An or-chain comparing a value against a different set of members is a different decision, kept as a row with its reason, not hidden by the scanner.
- 2026-12-12, by ruling ([#491](https://github.com/maxon-lang/maxon/issues/491) ruling 15, applied in [#460](https://github.com/maxon-lang/maxon/issues/460) stage 12):
  - **Ceiling mode is removed and every area is audited.** A ledger file's first line is `audited`, with one row for each group, and no area holds a count. Sections 1, 3 and 6 above describe the ledger as it was approved, with ceiling areas beside audited ones; there is no ceiling check, no `ceiling N` header, no count to write after a fold and no seeded ceiling any more. A fold that takes a group out leaves its row stale, and the step fails until the row is deleted. A missing ledger file's message says to write it as `audited`, and a first line other than `audited` (`ceiling N` included) is a malformed header. The acceptance case "a ceiling area over its ceiling fails" is gone with the mode; the cases on audited areas, headers and area assignment pin what remains, and the cases that used ceiling ledgers are written on audited ones.
  - **The cause explanation moved onto audited mismatches.** In a focused gate, which knows the change's paths, a stale row or an unexplained group in an area that holds no changed file names its cause: the groups that now join the area to a changed file, or, with none, that the problem is a group that held a changed file's place before the change. It was the cause of a ceiling area's moved count. The two cause cases are rewritten onto audited ledgers.
  - **Ruling 15 (R6).** In one statement, a run of two or more operands of one binary operator that align at a period counts one period toward a copy's size, not one for each operand. This amends the 2026-12-07 sentence about or-chains kept as rows, but only for chains that reach the size through their own period. Enum-qualified constants stay alike under ruling 13, so an or-chain comparing a value against a different set of members is still a different decision, kept as a row with its reason.
