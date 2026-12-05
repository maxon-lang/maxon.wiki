# `maxon lsp` returns on the rewritten compiler, with the checked-state cache it needs (#405)

STATUS: AWAITING APPROVAL
REV:    1
BASE:   77759e7350, tree clean, 2026-12-05

## 1. The problem

The compiler has no language server: `maxon lsp` is refused as an unknown command (`maxon-bin/commandline/commandline.maxon:345`), and every check is a fresh process whose only memory is the build cache. An editor that sends `initialize`, then `textDocument/didOpen` for a file with an error, should receive `textDocument/publishDiagnostics` for it with the error's quick fix offered by `textDocument/codeAction`. It should also be able to edit the buffer and get the diagnostics again from a re-check that redoes only the edited module and the modules that name it. Today it receives nothing, because the process exits with "unknown command".

## 2a. Source facts

- **Layers** (`docs/COMPILER.md:1010-1028`): diag, table, mxdbg, ast, syntax, project, resolve, check, ir, opt, backend, interp, fuzz, debugger, commandline, projectfile, driver.
  - The compile entry points (`buildPath`, `compile.maxon:21`; `startCompile`, `executor.maxon:461`; `compileLoaded`; `SharedLibrary`, `compile.maxon:225`; `SharedRuntime`, `:101`) live in `driver` and are not exported.
- **Commands:**
  - Each is a `CommandEntry.make(...)` row in `commandEntries()` (`commandline.maxon:98-125`), and options are rows in `optionEntries()` (`:162-258`).
  - Dispatch is the if chain in `driver.run` (`driver.maxon:240-267`), which panics on a word it does not handle (`:268`).
  - `commandline.maxtest` iterates the roster.
- **Checking in one process:**
  - `finishCompile` exits the process unless `keepsRunning` is set (`executor.maxon:364-367`).
  - Modules before `Compile.first` are frozen and not recompiled (`graph.maxon:460-480`).
  - `fix` re-checks in a loop inside one process: a library copy, then `loadFilesInto`, then `compileLoaded` (`driver/fix.maxon:418-467`).
  - `project.SourceFiles` holds files in memory, but it replaces the directory listing rather than overlaying it (`project.maxon:434,460,952`).
  - Nothing keeps a module's checked products in memory across compiles, and nothing re-checks one changed module while keeping the rest. The on-disk `.checked` files (`cache.maxon`) serve build, run and test, never `check`.
- **Diagnostics:**
  - `CompileError` has `code`, `message`, `file`/`line`/`col` and `site` (module and start byte), but no end offset and no severity (`diag.maxon:94-146`).
  - Fixes are already data: `Fix{kind, edits}` and `FixEdit{module, begin, until, text, file, fileBegin, fileUntil}` (`diag.maxon:18-56`), placed in files by `ast.locateFix` (`positions.maxon:361`).
  - `syntax.Edit` and `applyEdits` exist for a language server (`COMPILER.md:4147`).
- **Positions:** columns are byte offsets and `FileSpan.lineStarts` maps them to lines (`positions.maxon:62`). No UTF-16 mapping exists in `maxon-bin`. The library has `text/json/utf16.maxon` and the built-in `UTF16View`.
- **Resolution data for definition and hover:**
  - `Resolution.decls` maps a node to its declaration through `ast.nodeDecl` (`state.maxon:322`).
  - `Typing` holds `names`, `members`, `calls`, `types` and `locals`.
  - Positions come from `Tree.posOf`, `declNameStart` and `exprExtent`.
  - Every block in the tree carries its label.
- **Library:**
  - `Console.stdin()` reads stdin as bytes (`readBytes`, `readUntil`).
  - `Json.parse` and `Json.stringify` handle JSON.
  - `StreamingSubprocess` runs a long-lived child (`stdlib/system/subprocess/Subprocess.maxon:890-981`). `MxSubprocessError.busy` already exists for a sharing violation at spawn (`:336,880`), which is #291's typed case.
  - `File.info` gives file times and sizes.
  - There is no `helpers/stream/contentLengthFrame` (the old file is 83 lines at `385da0e54d^`).
- **The old server** (`385da0e54d^:maxon-bin/Compiler/Lsp/`, 30 files, 11,559 lines; `EditorFacts`, 299 lines):
  - The process model: answer in its own process, or relay to the checkout's slot compiler as `lsp-server --relayed`, replaying the session when the slot changes.
  - One method registry feeds both `initialize`'s capabilities and the dispatcher.
  - Methods: lifecycle; full-document sync; `publishDiagnostics` (a fast check, then a 300 ms-debounced project check); codeAction (quick fixes and fix-all); definition; hover; completion; formatting; documentSymbol; foldingRange; linkedEditingRange; rename (label pairs); semanticTokens/full; `maxon/generateIR`, `maxon/listProjects`, `maxon/workspaceTrust` and `maxon/projectLoading`.
  - Its feature handlers read the lexer's tokens, because its compiler stopped on a broken buffer.
  - Defects designed in here:
    - #48: only one unsaved buffer overlays the project check.
    - #165 and #166: label pairing walks tokens, twice and differently.
    - #215: child-stderr retention is copied.
    - #296: the slot stamp is size plus whole-second mtime.
    - #303: the busy wait stops when the slot is unreadable.
    - #304: the doubling pause is written twice; the one to use is `Directory`'s.
    - #291: a busy spawn is a typed case that the relay re-checks on a timer, never latching it and never giving up.
    - #338: hover names a type argument from the wrong site.
  - Full reports: survey-source.md, survey-old-lsp.md and survey-spec.md, in the planning session's scratch.

## 2b. Spec-surface facts

1. **Owners.** No `specs/` file owns the language server or editor behaviour; only prose mentions it (`specs/expected-expression-error.md:15,37`, `specs/shebang.md:33`).
   - Neighbouring corpora:
     - `tests/fix` (`.fix`/`.fixed` pairs): fixes per diagnostic.
     - `tests/errors` and `tests/check`: diagnostics.
     - `tests/modules/<case>/main.maxon`: command-line cases, with `// maxon:` and `// expect-*:` directives (`maxon-bin/driver/buildcase.maxon:11`).
   - No gate step owns the language server.
2. **Existing cases.** No test pins `lsp` as unknown or "not yet"; only docs do:
   - `README.md:70,77-80`
   - `docs/CLI_REFERENCE.md:300,532`
   - `docs/DIFFERENCES.md:1797,1816-1817`
   - `docs/QUICK_REFERENCE.md:1694`
   - `docs/WRITING_MAXON_CODE.md:10`
   - `docs/RELEASING.md:234-235`
   - `docs/COMPILER.md:706`

   Gated off until the server returns: `scripts/extension-release-gate.sh:34-40`, `vscode-extension.yml`, `install-script.yml:239,623`.
3. **Neighbours.**
   - The corpus walker collects every `*.maxon` under each `tests/` directory except `modules` and `bench` (`maxon-bin/driver/test.maxon:429-442`, also `:754-755,806-808`), so a harness `.maxon` without `main` in `tests/lsp` would be run as a program.
   - A `.maxtest` corpus is run by `maxon test <dir>`, which needs a gate step in `gate/suites/suites.maxon` (a `Work` member near :233, a `Step.make` near :317, a `perform` arm near :405) and in `gate/check/focused.maxon` `ruleOf` (:163-205) with `focused.maxtest:35`.
   - The old corpus (`385da0e54d^:tests/lsp`) has 360 files: 353 `.maxtest` with one test each, 4 harness `.maxon` (`LspClient`, `QuickFixProbe`, `RelayHarness`, `SemanticTokenDecoding`), `lsp.maxproj`, `ci.txt` and one fake slot fixture.
   - `LspClient` spawns the real compiler over framed JSON-RPC and asserts typed results.
   - `verify-recheck` was an old developer command whose cases lived in `tests/warmRebuild/` and `tests/define/`.

## 3. The approach

**A language server built on the compiler itself, not the lexer.** The rewritten compiler checks past a failed declaration ("a failed declaration is marked, not fatal"). Every answer therefore comes from the checked state of the current buffers: diagnostics and quick fixes from `CompileError` and `Fix`, and definition, hover, symbols, labels and rename from `Resolution`, `Typing` and the tree's blocks. That one block model is the tree's own, which designs out #165 and #166. The old token-reading half (lexical hover and definition, the corpus of signature-folded files) is not rebuilt.

- **The checked-state cache** is a driver-owned in-memory store of each module's checked products, keyed by module, with the source digest it was checked from.
  - An edit marks the module and every module that transitively names it as stale.
  - A re-check runs the existing stage scheduler with the fresh modules frozen. This generalises the existing frozen prefix of `Compile.first` from a prefix to any set.
  - The source of a check is an **overlay**: `project.SourceFiles` grows from replacing the directory listing to overlaying it, so every open buffer reads as unsaved (#48).
  - The same store serves the in-process re-check test.
- **One JSON-RPC core** in its own module, below `lsp` and reusable by MCP (#407):
  - Content-Length framing in `stdlib/helpers/stream/contentLengthFrame.maxon`.
  - Message parse and serialize, the error codes, request versus notification, and a method registry that both `initialize`'s capabilities and the dispatcher read.
- **`maxon-bin/lsp/`** holds:
  - the session loop, open documents with their versions, UTF-16 position mapping and the publishing of diagnostics (a result for a stale version is dropped);
  - `codeAction` quick fixes and fix-all;
  - definition, hover (with #338's type-argument site), documentSymbol, foldingRange, linkedEditingRange, rename, semanticTokens, completion and formatting (`syntax.formatSource`);
  - the `maxon/*` extensions the shipped clients call.

  It sits below `driver` and receives the compile service through an interface that `driver` implements, so the layering holds. `driver.run` dispatches `lsp` to it.
- **The relay** comes back with its defects designed in:
  - a slot stamp that tells a same-size replacement within one second apart (#296);
  - one attach door re-entered on a timer through `Directory`'s doubling pause, never latched, with no give-up bound, re-checking even an unreadable slot (#291, #303, #304);
  - one capped child-stderr retention in the subprocess library, used by the relay and the test harness (#215).
- **The command is `maxon lsp`**, as #405's title and `docs/CLI_REFERENCE.md:532` say. The repository's own clients and scripts that spawn `lsp-server` move with it, except `vscode-extension/` (#406).

**Alternatives rejected:**
- *Port the old lexer-based server through `convert/`.* It would rebuild the #165/#166 class and a second, token-level model of the language beside the compiler's.
- *No in-memory cache; re-check everything on each edit.* That is #405's missing piece, and it is too slow per keystroke on a large project.
- *Put the server in `driver`.* `driver` is the top layer, and MCP could not reuse the core without it.
- *A fresh `maxon check` child per edit.* That is a process per keystroke and keeps no state.

## 4. Blast radius

The implementers' partition (disjoint):

- **A, the cache** (opus):
  - `maxon-bin/driver/` (executor, graph, compile, a new cache-store file);
  - `maxon-bin/project/project.maxon` (the overlay);
  - the in-process re-check `.maxtest` in `maxon-bin/driver/`.
- **B, the RPC core** (sonnet): `stdlib/helpers/stream/contentLengthFrame.maxon` with its `stdlib/files.txt` line, and a new `maxon-bin/jsonrpc/`.
- **C, the server** (opus): `maxon-bin/lsp/`, plus the `lsp` row in `maxon-bin/commandline/` and its dispatch arm in `driver.maxon`. C works after A's interface and B's core exist.
- **D, the relay** (opus): `maxon-bin/lsp/relay*`, plus the shared stderr retention in `stdlib/system/subprocess/`.
- **E, the corpus** (sonnet):
  - `tests/lsp/` and its harness, converted;
  - the corpus walker's exclusion in `maxon-bin/driver/test.maxon`;
  - the gate step (see §8).
- **F, the docs** (sonnet):
  - `docs/CLI_REFERENCE.md`, `DIFFERENCES.md`, `QUICK_REFERENCE.md`, `WRITING_MAXON_CODE.md` and `RELEASING.md`;
  - `README.md`;
  - the hand-written `website/.../cli/editor.md` and `later-releases.md`;
  - `claude-code-plugin/.lsp.json` and its `plugin.json`, and `scripts/lsp_smoke.py` and `test-lsp-codeaction*.py` (the command name).

## 5. Obligations

- No target-specific code: the server is portable Maxon.
- No new diagnostic, unless the cache needs one; none is expected.
- No change to `runtime/`.
- A new `stdlib/` file is hand-written and graduated, with its `files.txt` line.
- The new modules are added to the layer list. That list is in `docs/COMPILER.md`, which #448 is changing (see §8).
- `maxon-bin/` changes, so `gate land` times the self-compile.
- No `RELEASE_NOTES.md` entry: `lsp` is new to this compiler, and a command name is not such an entry.
- Docs: `docs/CLI_REFERENCE.md` owns the command; the website's `editor.md` and `later-releases.md` are hand-written.

## 6. Candidate acceptance

Each is red today because `maxon lsp` is an unknown command or the module does not exist:

- `tests/lsp/` converted from `385da0e54d^` for the methods above:
  - diagnostics, including the lifecycle case;
  - quick-fix, definition, hover, symbols and folding, rename and linked editing, semantic tokens, completion and formatting;
  - the relay cases, among them a busy slot, a same-size replacement within one second, and an unreadable slot.

  Left out: cases of features the rewritten compiler does not have (scriptlib, lint: `DIFFERENCES.md:1798-1801`) and #71's root-only case. Each exclusion is named in the corpus's notes.
- The in-process re-check test in `maxon-bin/driver/`. A check, an edit and a re-check give exactly the diagnostics of a fresh check (stability), clear a fixed error (clearing), and leave untouched modules unchecked (isolation). It is red because no cache exists.
- New cases for #48 (two unsaved buffers, where one names a declaration only the other declares) and #165 (an `end 'c'` label around a character literal `'c'`).
- `tests/modules/…`: `maxon help lsp` describes the command.

## 7. Staging

ONE `/land`. Nothing meets the staging test: the rewritten compiler needs no seed for this, no red predates it, and there is no ruling for two deliverables.

## 8. Open questions

1. **Approve the approach**: the compiler-based server, the in-memory checked-state cache with an overlay, the JSON-RPC core in its own module `maxon-bin/jsonrpc/`, and the relay with its defects designed in.
2. **The command name**: `maxon lsp` (recommended, #405's title), or `lsp-server` as the old compiler and the shipped clients spell it.
3. **Files held by other tasks**:
   - The `tests/lsp` gate step needs `gate/suites/suites.maxon` and `gate/check/focused.maxon`.
   - The layer list and the checked-state cache's description are in `docs/COMPILER.md`.

   Both are being changed by #448. Recommended: this change makes those small edits after #448 lands, rebasing on it; otherwise #448 adds them.
4. **Scope**: the full method set the converted corpus covers, in one landing (recommended, as #405 says the corpus returns). Alternatively, diagnostics and quick fixes now, with the other methods as their own tasks.

## 9. Amendments
