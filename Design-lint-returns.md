# `maxon lint [--tests] [--fix]` returns: every build rule plus E3064, E3065, E3092, E3219, before code generation (#414)
STATUS: LANDED b6e9d408 (2026-12-12; stage 1 at 4ad83900)
REV:    3
BASE:   f3cfa21d8, tree clean, 2026-12-11

## 1. The problem

There is no `lint` command, and none of maxon's four lint rules is checked. The program below compiles clean under `maxon check` today; `maxon lint` should refuse it with all four findings, and `maxon lint --fix` should repair it to a program that lints clean.

```maxon fragment
// lib/helpers.maxon
export function helper() returns int          // E3092: nothing outside lib/ names it
	return 1
end 'helper'

function orphan() returns int                 // E3219: unmarked, nothing live names it
	return 2
end 'orphan'

// main.maxon
function doubled(n int) returns int
	return n * 2
end 'doubled'

function main() returns ExitCode
	let unread = lib.helper()                 // E3219: a local nothing reads (the #414 ruling)
	doubled(3)                                // E3064: result of pure function 'doubled' must be used
	makeFile()                                // E3065: result of 'makeFile' is not used
	return 0
end 'main'
```

Expected: `lint` prints the four findings in build's format on stderr and exits 1. `lint --fix` deletes `doubled(3)`, rewrites `makeFile()` to `_ = makeFile()`, removes `export` from `helper` (and then, in a later round, `helper` is deleted if nothing names it), and deletes `orphan`. The 97 spec cases skipped as "maxon's lint rules ... minimaxon has no lint" pass.

## 2a. Source facts (new compiler)

- **Diagnostics table.** `maxon-bin/diag/codes.tsv` has five columns, `constant code maxon halts meaning` (header lines 1-11). `tools/gen/diag/codes.maxon:15` fixes `codeColumns = 5`, and line 77 refuses any other count. The generator writes `codes_gen.maxon`: one `export let errX = "Exxxx"` per row, plus `codeHalts(code)`. `halts` is the only per-code property. There is no ErrorCode enum and no severity.
- **The four codes have no rows.** E3064, E3065, E3092 and E3219 are `code` rows of `maxon-bin/driver/skips.tsv:53,54,57,58`, and E3092 and E3219 are in the `expect` row at line 103. `tools/gen/diag/skips.maxon:99` refuses a `code` row whose number is also in codes.tsv.
- **Site sync.** `website/scripts/sync-docs.mjs:652-693` takes the fields by position, `[constant, code, maxonCase, , meaning]`, so a new column must be appended last or the destructure changes.
- **Commands.**
  - The roster is `commandline/commandline.maxon` `commandEntries()` (113-144) and `optionEntries()` (181-297). `--tests` is taken only by `check` (214). `CommandEntry` carries a `BuildCache` column.
  - Dispatch is `driver/driver.maxon` `run` (182-322); `check` goes to `checkPath` (450-458), which calls `buildPath(path, output: "")`.
  - Goals: `compile.maxon:12-16` `goalOf` gives `instances` when there is no output. `tasks.maxon:1339-1360` `addCheckTasks` adds bodies, verify, endCheck, lower and the project `program` task, and stops before emit and link.
  - The **IR is lowered in a `check`**, so a whole-program pass over the IR can run in the `program` task without code generation.
- **Diagnostics flow.** `executor.maxon` `finishCompile` (345-397) runs `keepEarliestErrors`, then `hiddenInLibrary`, then `locateAllErrors`. Printing is in `driver.maxon:544-563`.
- **The fix engine** (`driver/fix.maxon`).
  - `fixProgram` (662-718) repeats rounds (`maxFixRounds = 64`) of `checkFixing`, then `chooseFixes`, then `applyRound`/`applyChoice` (`syntax.applyEdits`, then `syntax.formatSource`). A round that leaves a file unparsable is undone.
  - Repairs are `diag.Fix {kind, edits, standing onlyChange|choice}` (diag.maxon:18-68), attached by `check/fixes.maxon` constructors. `discardFix` (fixes.maxon:1339-1352) already deletes a statement's whole line.
  - `holdsKind` (fix.maxon:1471-1476) is a hand-written `StringList.contains`, and `addKind` (540-545) repeats it. `isCompound`, `at32` and `isBlank` (fixes.maxon:227, 197, 1381) have look-alikes in `table/text.maxon:27`, `driver/rename.maxon:410` and `driver/rewrite.maxon:415`.
- **No purity notion exists in the source checker.** `ast.FuncFacts` (ast/types.maxon:691-717) has no effect fact. `Checker.acts` counts calls for E3067 only. The IR has op effects in `ir/ops.tsv` (used by `opt/motion.maxon:57` `Motion.pure`).
  - Bare call statements are checked in `check/stmts.maxon` `checkExprStmt` (229-271); the result type is known at 262. `_ = e` is `checkDiscard` (114-137).
- **No reverse reference index.**
  - `ast.Resolution.decls` (ast/tables.maxon:464-506) maps a node to its DeclRef, with module `deps`. Typing's `names` maps a node to a local or a decl (tables.maxon:126-138, 380).
  - The checker's `LocalEntry` (ast/types.maxon:879-918) has no read count.
  - Visibility is `ast.Visibility {unexported, exported, everyone}` (ast/decls.maxon:247-258). `isVisible` (303-309) makes `export` visible within `parentPath(ownerPath)`.
- **LSP** runs the same pipeline as `check`: `driver/store.maxon:339-357` `discoverChecked` with `goalOf("")`. Every finding is severity error (`lsp/diagnostics.maxon:1-36,140-151`). Quick fixes are `Finding.fix` (`lsp/actions.maxon`).
- **Tests.** `check --tests` loads every `.maxtest` through `project.addEveryTestFile` (store.maxon:474, project.maxon:1896). `check <file>.maxtest` goes through `testFileProject`. `testrun.maxon` stages a copy and is not used.
- **Spec runner.** `driver/spec.maxon` compiles every case by the build path (`compileSpecSource` → `compileSourceWith`/`compileFilesWith`, 2139-2182), with no mode per case.

## 2b. Spec-surface facts

- **Skipped as lint.** 97 cases in 14 spec files carry `skip: language difference: maxon's lint rules ... minimaxon has no lint until after the cutover`.
  - By file: discarded-results 48, unused-export 16, unused-file-private-declaration 12, type-name-collision 9, directory-scope 2, top-level-let 2, and one each in aes, aes-gcm, discarded-tuple-result-effects, public-keyword, self-type-member-expression, signature-type-visibility, static-method-statement and tuple-assign.
  - 5 more expect these codes but are skipped for other reasons: withIterator ×3, SharedValue ×1, and `if let _ = try` ×1. They stay skipped.
  - The skip reason cites a heading DIFFERENCES.md no longer has.
- **Messages** (maxon's, pinned by these cases):
  - E3064 `result of pure function '{subject}' must be used`
  - E3065 `result of '{subject}' is not used (use '_ = expr' to discard)`
  - E3092 `exported {noun} '{name}' is never referenced outside its declaring directory`
  - E3219 `unused {noun}: '{name}' is not exported and nothing live in its directory names it; delete it`
- **maxon's rules** (old compiler, `../maxon-old`):
  - **E3064/E3065.**
    - The sites are a bare call statement, `_ = f()`, an all-`_` tuple, and a bare math intrinsic.
    - A void callee and a chainable callee (receiver in, its type out) are never flagged.
    - An effect-free callee gives E3064 at any site. Any other declared callee gives E3065 at a bare statement only.
    - "Effect" is any of: a write to a parameter or a non-local record; an undeclared or non-allow-listed runtime callee; async, await or service ops; raw intrinsics; a drop that may release a resource; never returning; or a call of an impure callee. Writes to records the function itself made do not count.
    - Witness dispatch closes over the candidates of a method name. Closures handed down through helpers are tracked (EffectSummary.maxon).
    - Repairs: E3065 inserts `_ = `. E3064 deletes the statement's lines only when it stands alone on its lines and every op of it, the call included, is effect-free and cannot abort.
  - **E3092.**
    - It covers `export` functions, types, typealiases and top-level bindings that no file outside the declaring directory's subtree uses. The root directory counts as a directory.
    - Exempt: entry points, methods (their type answers for them), and a type a reached exported signature needs.
    - Uses include calls, type names in signatures, member and match access, `Owner.member` and names spelled in inactive `#if` arms.
    - Repair: delete `export` through the start of the next token.
  - **E3219.**
    - It covers unmarked top-level free functions, constants, struct, enum, union and interface types.
    - Liveness: a candidate is live when it is named from outside every candidate, and liveness propagates along edges from candidate to candidate, so cycles stay dead. Names in inactive `#if` arms count.
    - Repair: delete the declaration with its attached comment lines and one blank line.
  - Both audits run only when the program has no other diagnostic, and E3219 only when there is no E3092.
- **maxon's unused local is E3012**, a style rule this task leaves out (assignment, decision 5). The #414 ruling asks E3219's cases to include a local `let`; see §8, Q2.
- **CLI corpus.** `tests/servers/cli` has 44 cases and no lint case. The format: a `test` stages a tree outside the checkout, then `harness.spawnCompiler` and `harness.expectRun`.
  - The old compiler had 112 `tests/cli/lint-*` cases. Those whose surface this compiler has return (§6).
- **LSP corpus.** `tests/servers/lsp/NOTES.md:15-22` lists 8 lint cases removed for #414, and line 38 two hygiene cases rewritten. The cases are in git at 385da0e54d^ under `tests/lsp/`.
- **`tests/fix`.** These are `.fix`/`.fixed` pairs; the program must check clean within two rounds (COMPILER.md:707). None concerns lint.
- **Docs claiming there is no lint:**
  - CLI_REFERENCE.md:1054 ("Not yet"), with no Commands row.
  - DIFFERENCES.md:789, 1825-1830, 1884 and 1901.
  - SPECS.md:305-308.
  - LANGUAGE_REFERENCE.md:3506 and 4934.
  - QUICK_REFERENCE.md:188, 347, 465 and 1699.
  - WRITING_MAXON_CODE.md:10 and 1614.
  - BEST_PRACTICES.md:486.
  - The hand-written website page `cli/later-releases.md:18,26`.
  - RELEASE_NOTES.md:529 claims `spec-test` reports E3092; that is true again after this change.

## 3. The approach

- **The tier is one column of `codes.tsv`.** A sixth column, `tier`, appended after `meaning`, takes the values `build` or `lint`.
  - The generator emits `codeTier(code)` beside `codeHalts`.
  - A compile carries the tiers it checks (`build`, or `build` and `lint`).
  - Each lint rule's pass asks that one predicate with its own code before it runs, so `build` and `check` pay nothing.
  - `finishCompile` panics if an error of an unchecked tier reaches it. That makes it an internal error, never a silent filter.
  - No command keeps a list of codes.
- **`lint` is `check` with the lint tier.**
  - `maxon lint [--tests] [--fix] <path>` takes the same paths and the same project loading as `check`. `--tests` is `check --tests`'s `addEveryTestFile`, never testrun.
  - Clean, it prints `Linted <paths>` and exits 0. Otherwise it prints build's diagnostics and exits 1.
  - `--fix` is `fixProgram` with the lint tier: the one repair engine, applying each finding's `onlyChange` repair round by round (choices stay `fix --choices`'s).
  - The spec runner and the LSP compile with the lint tier, as maxon's did. That puts the 97 cases in reach, and the 8 LSP cases return.
- **A lint compile has a goal of its own, `Goal.linted`**, a new member of the closed `Goal` set.
  - It lowers bodies unoptimized, makes no code, and reaches the project `program` task. Every `match` over `Goal` names it, and the `== Goal.instances` early returns become one predicate.
  - The tier set lives in `Options` and in `CompileKeyInputs`, so lint entries never mix with build entries.
  - A lint compile uses the build cache: an entry carries its module's unjoined effect facts, discard sites and reference product. The join runs in the program task on every compile.
  - The spec runner's shared library is prepared at the lint tier, and its facts ride on `SharedRuntime`.
- **E3064/E3065: effect-freedom is a per-module fact**, like Go's go/analysis facts and like this compiler's own `Product.verdicts` and `Leaves`.
  - It is computed from each module's IR as lowered, before expansion and optimization, so a verdict is a property of the program.
  - It is joined callee-module-first in a module stage that reads the modules it names (modules are acyclic, E2012), and stored on `Product`.
  - The analysis lives in `opt`, beside `motionOf`'s per-op classification. `driver` only wires the stage (`tasks.maxon`, `graph.maxon`, `executor.maxon`).
  - A function's fact holds:
    - its own effect bit;
    - the parameters it writes;
    - the function-typed parameters it calls, directly or by forwarding them;
    - its call sites, with their argument bindings.
  - The program task joins the facts as a least fixpoint over the call graph. A bound `Closure` is judged by its body (a write to a capture is an effect), a `FuncValue` by its function's fact, and any other value is an effect.
  - A `CallWitness` through an interface value is an effect. A constrained type parameter is bound per instance, so its calls are direct already.
  - A built-in is judged from what its lowering emitted at that call site. One ir function wraps `intrinsicCall` and records, at the lint tier, the ops' effect bits, `rtEffects`, and callees.
  - A built-in earns E3064 when that record shows no effect, and never earns E3065.
  - Runtime entries' effect-freedom is a new `effects` column on the entry rows of `ir/runtime_entries.tsv` (a table, not a hand list).
  - Discard sites (a bare call statement, `_ = e`, an all-`_` tuple, a bare math intrinsic) are a `Typing` map written by `check/stmts.maxon`. Each site is given its verdict by maxon's rules (§2b).
  - Repairs: E3064 uses `discardFix`, only when the statement's ops are effect-free and cannot abort. E3065 inserts `_ = `.
- **E3092/E3219: each module's outgoing references to top-level declarations are a per-module `Product`**, built at the end of its check.
  - They are read from every reference map: `Resolution.decls`, `Resolution.memberRefs`, `Typing.names`, `calls`, `members`, `structLits`, `closures`, `iterations` and `hooks`, plus the names spelled in inactive `#if` arms.
  - Kept and restored modules contribute too. The program task in `driver/` joins them.
  - E3092 credits a use from outside `parentPath(owner)`.
  - E3219 is a liveness walk. Roots are marked declarations, entry points, tests and methods of marked types; edges run from the enclosing top-level declaration of a reference.
  - A local `let`/`var` nothing reads (params and `_` excluded) is also E3219, found from `Typing.names`' local entries, with its own `messages.tsv` row.
  - Repairs:
    - delete `export`;
    - delete the declaration with its comments;
    - rewrite an unread local `let x = e` to `_ = e` (`onlyChange` only where the value's drop releases nothing; a `var` assigned after it is bound gets no fix).
  - Both run only when the program has no other error (maxon's rule).
- **Folds in the area:** `holdsKind`/`addKind` become `StringList.contains`. `isBlank`, `isCompound` and `at32` fold with their look-alikes where the duplication ledger groups them.

**Alternatives rejected:**
- Filtering lint codes out of `build` after computing them: it pays the effect summary on every build, and maxon measured −8% from skipping it.
- A hand list of lint codes in the driver: the assignment's structural cause is that no list exists.
- A purity fact computed by the source checker: purity needs callees' bodies across modules, and closures. The IR has both, and op effects are already tabled.
- Token-scanning liveness as maxon did: the resolver already knows every reference, and scanning tokens re-derives that and confuses same-named declarations. Only inactive `#if` arms, which no resolver reads, are scanned.
- A second rewriter for `lint --fix`: the assignment rules one engine.

## 4. Blast radius

- **Stage 1** (the tier, the command, E3064/E3065) — about 25 files:
  - `diag/codes.tsv`, `messages.tsv` and their generated files; `tools/gen/diag/codes.maxon`; `website/scripts/sync-docs.mjs` only if the column needs it.
  - `driver/skips.tsv` and `skips_gen`.
  - `commandline.maxon`: the lint row and its options only.
  - `driver/driver.maxon` (dispatch), a new `driver/lint.maxon`, a new `driver/effects.maxon`, `driver/fix.maxon`, `driver/executor.maxon`, `driver/compile.maxon`, `driver/tasks.maxon` (the program task), `driver/spec.maxon` and `driver/store.maxon` (the LSP tier).
  - `check/stmts.maxon`, `check/fixes.maxon` and wherever the site record lives (`ast` tables or the checker's output).
  - `ir/runtime_entries.tsv` and its generator output; `lsp/diagnostics.maxon` if needed.
  - Tests: `tests/servers/cli/lint-*`, `tests/servers/lsp` (the E3064/E3065 cases and `NOTES.md`), and spec files whose skip lines go.
  - Docs.
- **Stage 2** (E3092/E3219): a new `driver/references.maxon`; `driver/lint.maxon`; `check/fixes.maxon`; the remaining spec files, LSP cases and docs.
- **Partition** (one implementer per row, disjoint files):
  - (A) tier column, generator, command and `--fix` wiring, spec runner, LSP tier, docs.
  - (B) discard sites in `check/`, the effect facts in `opt/`, and the new stage in `driver/tasks.maxon`, `graph.maxon` and `executor.maxon`. (A) takes `Goal.linted` and `Options`.
  - Stage 2 is one implementer.

## 5. Obligations

- Four new `codes.tsv` rows, each with a user-facing description (meaning column), in the 3xxx (semantic) band at maxon's numbers. Their `messages.tsv` templates; then `gate generate`.
- The skips.tsv `code` rows for the four go, and so does the `expect` row's lint line (split per stage). Then `maxon fix specs` drops the skip lines, and `gate specs --record` records the cases on the files touched.
- No `runtime/` change and no new IR op. There are no target arms: the change is front end only.
- Docs:
  - CLI_REFERENCE gets a Commands row and loses the "Not yet" line.
  - DIFFERENCES drops 1825-1830's lint clause and 1884; 789 and 1901 are rewritten.
  - The other docs listed in §2b are made true.
  - SPECS.md §5 changes: the runner now enforces lint.
  - The website later-releases row goes. Then `node website/scripts/sync-docs.mjs`.
- `lint` is new and additive, so it needs no release note.
- The duplication ledger is re-scanned and rewritten at rebase, never hand-merged.

## 6. Acceptance (each RED today because there is no `lint` and no rule)

- **Specs:**
  - Stage 1: every lint-skipped E3064/E3065 case (discarded-results ×48 less the E3092/E3219-free subset, aes, aes-gcm, discarded-tuple-result-effects, self-type-member-expression, static-method-statement, tuple-assign, top-level-let ×2).
  - Stage 2: every E3092/E3219 case (unused-export ×16, unused-file-private-declaration ×12, type-name-collision ×9, directory-scope ×2, public-keyword, signature-type-visibility).
  - Each is red today because it is skipped and, unskipped, compiles clean.
  - New cases in `unused-file-private-declaration.md`: a local `let` never read, a local read only by another unread local, and a local bound by `let _`-free code that is read (green control).
- **CLI corpus `tests/servers/cli/`:** these return from 385da0e54d^ where the surface exists:
  - `lint-of-a-clean-program-says-linted-and-writes-nothing`
  - `lint-reports-a-discarded-pure-result`, `lint-reports-a-dropped-impure-result`, `lint-reports-an-unused-export` and `lint-reports-an-unused-unexported-declaration`
  - `lint-of-several-source-paths-lints-them-as-one-program`
  - `lint-with-tests-reports-a-discarded-pure-result-in-a-test-file` and `lint-with-tests-of-an-application-exempts-its-main`
  - `lint-fix-deletes-discarded-pure-results`, `lint-fix-discards-a-dropped-impure-result`, `lint-fix-drops-an-export-only-its-own-directory-uses`, `lint-fix-deletes-unused-unexported-declarations-with-their-comments`, `lint-fix-repeats-until-a-dropped-export-leaves-nothing-unused` and `lint-fix-leaves-a-discarded-pure-call-whose-argument-has-an-effect`
  - `build-compiles-and-runs-a-program-whose-only-faults-are-lint-findings`
  - Each is red today: `lint` is an unknown command, or build refuses nothing, which is the green control.
- **LSP corpus:** the 8 cases NOTES.md:15-22 lists, and the two hygiene cases at line 38 if their premise returns. Red because no lint finding is published.

## 7. Staging

**2 STAGES.** Stage 1: the tier, `lint`, `--tests`, `--fix`, E3064 and E3065. Stage 2: E3092 and E3219. The ground is a ruling of the task's assignment ("Expect 2 landings"), not a seed wall.

## 8. Open questions (what approval is asked for)

1. The tier mechanism as in §3: a sixth `tier` column, a predicate asked by each rule's pass, and a panic in `finishCompile` for an unchecked tier. Recommended.
2. **Unread local `let`/`var` is E3219** in this compiler, as the #414 ruling says, recorded in DIFFERENCES as a deliberate difference from maxon's E3012 (which stays an unchecked style rule). Repair: `_ = e`. Recommended over bringing in E3012, which decision 5 leaves to the maintainer.
3. The spec runner compiles every case with the lint tier, as maxon's did. Recommended; a passing case that gains a finding is fixed in its spec scaffolding.
4. The LSP publishes the lint tier. E3092/E3219 are claims about the whole program, published only from the project check if the LSP has a buffer-only check. Recommended.
5. `lint --fix` applies `onlyChange` repairs of every tier; `fix` stays the build tier. Recommended.
6. The MCP `check` lint case (`tests/servers/mcp/NOTES.md:11`) lives in an area another task holds. It is left listed, and raised with whoever coordinates.

## 9. Amendments

- **2026-12-12, rev 2.** The approval review refuted §2a's claim that a `check` lowers IR.
  - `goalOf` gives `Goal.instances`, and `lowersBodies(instances)` is false (graph.maxon:297-305), so `lowerModule` runs only `ir.findInstances` (tasks.maxon:955-959).
  - `holdProgram` returns at once (tasks.maxon:1430). `check` takes the build cache, and a restored module runs no stage after its constants (cache.maxon:316-318). The LSP store lowers nothing and keeps modules between checks (store.maxon:343-345).
  - Hence `Goal.linted` and per-module facts in place of a whole-program IR walk.
  - The reference maps also include `memberRefs`, `calls`, `members`, `structLits`, `closures`, `iterations` and `hooks` (tables.maxon:160-227,489,735).
  - The effects analysis moves from `driver/effects.maxon` to `opt`.
- **Rulings (rev 2):**
  - Q1, as recommended.
  - Q2: E3219 covers unread locals, with its own message row; the `_ = e` fix is `onlyChange` only where the drop releases nothing.
  - Q3: the spec runner uses the lint tier.
  - Q4: the LSP publishes the lint tier from its one check path, and kept modules contribute.
  - Q5: `lint --fix` covers every tier checked; `fix` stays at build.
  - Q6: the MCP case stays listed.
  - The `effects` column needs a change to the entry generator, `tools/gen/builtin/entries.maxon`, which reads columns by position.
- **2026-12-12, rev 3.** The implementer found three acceptance cases in discarded-results that need purity through closures, so the facts became per parameter and closure-aware (§3).
  - Built-ins are judged from their recorded lowering. A signature heuristic was refused: `Raw.loadAcquire` would earn a false E3064.
  - Rev 2's "no build cache under lint" is reversed: without the cache, every targeted spec run recompiles the library.
  - The area gains `tools/gen/builtin/outputs.maxon` (one emit call) and the regenerated `maxon-bin/mcp/instructions_gen.maxon`.
- **2026-12-12, fact.** A module loaded from the cache runs nothing after its constants. Its instances (`instCache`, ast/types.maxon:2747) and closure FuncIDs (check/closures.maxon:276) are never created, and no map from a link name to a FuncID exists.
  - So the facts hold every function and type reference as a link name, through a per-module name table, with references by index into it.
  - One form serves lowered, restored, loaded, kept and shared modules. The join keys facts by link name, as the linker matches symbols.
- **2026-12-21, ruling: the targets lint checks for a corpus case.**
  - Lint and fix (`lint`, `fix`, `lint --fix`, `rewrite --owners`) of a program in a checkout's corpus (`tests/`) check every target but those its `// unsupported-targets:` names, as the corpus runner does. Elsewhere they check every target.
  - One predicate, `corpusRunsOn`, serves `stageProgram`, `compilesCleanOn` and lint, so lint of a case agrees with `maxon corpus --target=<t>` of it on every host.
  - Refused: a column of the gate's target table read by the compiler (the gate's hosts are not a property of the program), and dropping a target for every corpus case.
  - A case is marked for a target only for a facility that target lacks: a call it cannot make (E3104); a test seam or platform API it does not have (E3004, E2004, E3011); a property of another target's code generation (running out of x64 registers, holding a vector). Any other failure there is a defect of the target.
  - The gate's wasm part compiles corpus cases for wasm32-wasi, compile-only, as `compilesFor` does for foreign targets: the focused gate compiles the cases a change touches, and CI's wasm lane compiles the whole corpus.
