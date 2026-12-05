# The gate gains a dupescan step and its ledger (task 1 of #460)
STATUS: AWAITING APPROVAL
REV:    1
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
    `cross-maxon-bin`, and anything else to `cross-tree`.
- **Ledger files** live in `tools/dupes/`, one `<area>.txt` each.
  - They sit outside `tools/gate/`, so a fold's ceiling change neither rebuilds the gate nor forces tier iii. No two audit
    tasks share a file.
  - Format: a header line, either `ceiling N` or `audited`.
  - Then rows separated by blank lines. A row is a `reason <text>` line followed by its place lines `<file>\t<scope>`, sorted.
  - A row is never keyed by line numbers.
- **Checks:**
  - **Ceiling area:** it fails when its count is over N. A count under N prints the number to set, but does not fail.
  - **Audited area:** it fails on any group that no row explains.
  - **Every area:** a row with no reason fails, and so does a malformed line.
  - **Explained:** a group is explained when its sorted (file, scope) pairs, duplicates kept, are within one row's pairs.
  - Paths in rows and in the comparison use `/`.
- **Ceilings** are seeded with today's counts, measured by the step itself on the landed tree.
- **Focused gate:** a new Match kind, a prefix AND a suffix. The rule is "a `.maxon` or `.maxtest` file under `maxon-bin/`,
  `runtime/`, `stdlib/` or `tools/` changed, or a file under `tools/dupes/`". The CI full gate runs it always.
- **Rules reworded:** `maxon-bin/AGENTS.md`, the `land` skill and the `code-review` skill point at the step and its ledger
  in place of "run dupescan by hand". The step's area report names the groups a change took part in.

**Pending ruling (QUESTION 110):** scope stability and path order.
- **(a)** This task fixes the scanner's scopes and normalizes its paths to `/` at the corpus. It adds
  `maxon-bin/dupescan/scopes.maxon`, the corpus or walk normalization, and `dupescan.maxtest` to the blast radius.
- **(b)** The step lands keyed on today's scopes, the gate normalizes paths, and the scope fixes are a separate task.

**Alternatives rejected:**
- **One ledger file:** every audit task would share it, and the plan forbids that.
- **Ledgers under `tools/gate/`:** every ceiling change would rebuild the gate and force tier iii.
- **Line-number rows:** they break on any edit above them, and #460 rules them out.
- **Failing a count under its ceiling:** a fold would go red for forgetting a number. The printed note is enough, and the
  audit tasks lower ceilings as they fold.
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
- **With (a):** `maxon-bin/dupescan/scopes.maxon` and `dupescan.maxtest`, plus the corpus path normalization in the dupescan
  module.
- **One implementer** works on disjoint files: the gate module, step and focused rule. With (a), a second takes the
  scanner's scopes and paths, and the gate implementer seeds ceilings after the scanner change is in the tree.

## 5. Obligations

- The gate is built by the seed, so `tools/gate/dupes` uses only what the seed compiles. Does the seed compile a program using
  stdlib `Json`? To be shown by the first gate build.
- No `*_gen` files and no diagnostics.
- With (a), the scanner change lands in `maxon-bin/`: a self-compile row is taken and a WATCH is read.
- Docs: `docs/COMPILER.md` (gate steps), and `docs/CLI_REFERENCE.md` if dupescan's output changes under (a).

## 6. Acceptance

- **`tools/gate/dupes/dupes.maxtest`** feeds a small JSON text and ledger texts to the checker. Cases:
  - a ceiling area over its ceiling fails, naming the area and both numbers;
  - at or under its ceiling it passes, and under it prints the lower number;
  - an audited area with an unexplained group fails, naming the group's places;
  - a group whose pairs sit inside one row passes;
  - a group split across two rows fails;
  - a row with no reason fails;
  - a malformed header fails;
  - the areas: a group in `maxon-bin/check` only goes to `check`, one in `check` and `ir` to `cross-maxon-bin`, and one in
    `stdlib` and `tools/gate` to `cross-tree`;
  - Windows paths compare equal to `/` paths.
  - All of these are red today because the module does not exist; the red run is against a stub that throws.
- **`tools/gate/check/focused.maxtest`:**
  - "the rules choose by the paths" gains the step's positive and negative cases, a `.md` under `maxon-bin` and a `.maxon`
    under `tests/`;
  - "every rule names a step" covers the new name.
- **By hand:** the step on the tree is green at the seeded ceilings. A planted copy of a ~60-token function in
  `tools/gate/check` fails the step, naming `gate`, and is then removed.
- **With (a), `maxon-bin/dupescan/dupescan.maxtest`** gains one case per scope defect:
  - an interface's requirement does not leak into the next declaration;
  - a parameter named `extension` opens no scope;
  - a character literal opens no scope;
  - `test 'codegen'` is a scope;
  - an extension's scope is `extension <target>`.
  - Each case is red on today's scanner.

## 7. Staging

ONE landing.

## 8. Open questions

- **Scope stability and path order:** QUESTION 110 and its addendum. The approval waits on that ruling.
- **Approval of the approach:**
  - the ledger location `tools/dupes/`;
  - the row format;
  - the area table, especially the `scripts` area including `tools/envrun`, `tools/fuzzshards` and `tools/sampler`;
  - a ceiling only fails when exceeded.

## 9. Amendments

(none)
