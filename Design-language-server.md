# `maxon lsp` returns on the rewritten compiler, with the checked-state cache it needs (#405)

STATUS: APPROVED 2026-12-05; questions over the whole program (callers, callees, implementations, symbols): LANDED 3c267f89 (2026-12-23). They read a second snapshot, taken with the tests, which is dropped ten minutes after the last question
REV:    5
BASE:   8f5de8afdf (rebased from 77759e7350), 2026-12-05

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

## 3. One disk record

The language server keeps one record of what it has read from the disk, and every disk read of a session goes through it (#537, #549). It also covers a library file added or removed between checks, which is seen as a change, and project-file inputs, which use the same test for "has this file changed" as every other file.

**Landings.** Landing A, the record and the store's reads (#537, commit c881ca14), is in effect. Landing B, placement and project-file rosters (#549, commit 0e8550e6), is in effect. Landing C, project-file inputs (#537, commit baf1aee2), is in effect.

**Why one record.** Without a single owner of what a session knows of the disk, every consumer reads the disk itself and nothing is shared:
- Each check discovers the project afresh: it lists the program's directories and the standard library's, reading each entry's kind with a call per entry.
- Each check stamps every module file, the library's ~186 among them.
- Each request's move test lists every program directory and stamps every module file again, per project, and never lists the library's directories.
- Placing a document lists every directory from it up to its workspace folder, with checkout tests, for every open document at every event.
- "Has this file changed" is decided in several ways, and a file's digest has more than one definition.

**The rules.**
1. **One record, keyed by place identity (#544).**
   - **A directory:** its stamp (modified and created times) and its entries. Each entry has a name and a kind; a link also has the identity and kind of what it names.
   - **A file:** its stamp and the digest of its bytes. A value derived from those bytes, such as a project file's roster, may be recorded beside them, valid while the digest is.

   No file text is recorded. The record is an index of readings, so no answer depends on how fresh it is.
2. **One rule of use.** An entry is used only after its stamp is read again and agrees.
   - When a directory is validated, each link it holds is resolved again.
   - A stamp is read before the content it vouches for.
   - Within one session event, or one load of a check, a stamp read once stands for the rest of it.
   - A reading modified or created less than 2 s before the moment of reading is used but not recorded, since coarse file times can hide a second write in the same tick.
   - On Windows a file's or directory's stamp is read from the object itself, never from its parent directory's entry, whose times NTFS updates lazily. An added or removed entry therefore moves its directory's stamp.
   - Nothing is refreshed by a notification or a background sweep (#520).
   - **"Moved" is one predicate.** A file moved when its digest changed; a new stamp over the same bytes moves nothing. A directory moved when its stamp changed, or when one of its links names another place or kind.
3. **One owner.** A service of the session holds the record frozen and replaces it whole when it learns something. Every stat, listing, digest and merge runs as a message of that service or inside a check's own service, never on the strand. A check's coordinator takes a view before each lap of the load and hands back what the lap learned. The load never asks the record mid-step (E3221). Queries carry the event's number, and the record reads each stamp at most once per event.
4. **One door to the disk.** Every function of the project layer that lists a directory, or reads a file's stamp or bytes, reads through the record view the load's `Walk` carries; the discovery functions are among them. A command-line load carries an empty view and keeps nothing, so `maxon build` and the server run one code path and cannot disagree.
   - **A partial listing** (only some names, such as the `.maxproj` names) is recorded with the names read and reused only for those names. A whole listing is never replaced by a narrower one with the same stamp.
5. **A module's source digest is made from its files' digests,** by one function shared by the parse, the store and the build cache's key.
6. **The store** reads library and program through the record. A stored check keeps the entries it used, the library's directories among them.
7. **Placement (#549).** The climb from each open document up to its workspace folder runs in the record's service from directory entries, once per event for every open document. The session keeps the climbs by document uri, renews them each event and empties them on a folder change. `placementOf` stays the one decider, computed in memory from the climbs, and the parse tier (library or not) is decided with the climb. A project file's roster, the nested-project test and the text read, goes through the record in a message of the service.
8. **Project-file inputs (#537).** A project file's declared inputs, the project files it delegates to and the project file itself are record entries and use the record's one moved predicate: a file moved when its digest changed. There is one digest definition and no separate stamping. A run's baseline keeps its moment rule: it takes the moment and the readings before the run, and the record is built at the run's end. Every stat and read of an input runs in the record service, never on the session strand.

**Precedent.**
- gopls's `memoizedFS` (one memo per session, a stat at every use, nothing kept for a file modified less than 2 s ago) and cmd/go's same 2 s cutoff are adopted.
- cmd/go lists a directory again at every use. Maxon instead trusts a directory's stamp, which changes whenever an entry is added, removed or renamed, because listing costs a call per entry. It still re-resolves links, since retargeting one may leave the directory's stamp alone.
- gopls's change notifications are refused (#520).

**Refused:**
- a disk read outside the record;
- a reading used without a fresh stamp from the current event or load;
- recording a reading inside the cutoff;
- a refresh by notification or sweep;
- a second definition of a digest or of "moved";
- recorded file text;
- placement computed on the strand from the disk.

**Not this class:** a handler waiting for a check inside the session loop (section 3a), the process ending below the command entry (#503), and child-process lifetime in the runtime (#504).

**Breaking:** nothing. The build cache's module keys change once. `docs/CLI_REFERENCE.md` states that a change on disk is noticed at the next change or request that reads it, with no notification needed, and describes the read gate in `MAXON_LSP_GATES`.

### The server and the checked-state cache

**The server answers from the compiler's checked state, never from tokens.** The rewritten compiler checks past a failed declaration ("a failed declaration is marked, not fatal"). Diagnostics and quick fixes come from `CompileError` and `Fix`. Definition, hover, symbols, labels and rename come from `Resolution`, `Typing` and the tree's own blocks, the one block model, which designs out #165 and #166. The old token-reading half is not rebuilt.

**A buffer that does not parse.** A syntax error in a body refuses that body, and the check reads nothing of it. Hover, definition and rename at a position inside a refused body or an abandoned declaration return the protocol's empty answer, never a token-level guess; everywhere else in the buffer they answer. Completion checks a speculative copy of the buffer with a placeholder identifier at the cursor, through the same overlay and store; this is rust-analyzer's marker-identifier completion. Without it, `x.` offers nothing.

**The checked-state cache.** The driver keeps an in-memory store of each module's checked products and, beside them, the module's diagnostics per stage.
- **Freshness is one key, made by one function in `maxon-bin/driver`, in two parts:**
  - **The reach part:** the path, the index and the source digest of the module and of every module it reaches. `checkedKey` calls the same function after #453 (`checkedKey` is the unit key plus the reach part), so no second hashing of sources exists. The store does not use `checkedKey` whole, because the unit key holds summaries with leaf IR and the store never lowers.
  - **The order part:** what the order task hands the check of the module, and of every module it reaches, from the whole project:
    - the entry role (`entry` or `second`, depending on whose `main` comes first);
    - the debug-stream name ids, which are numbered across every module;
    - the refusal the order's outcome carries (recovered, or failed before aliases: whether the module is broken or reaches a broken one, which the order task alone decides: a syntax error, a duplicate declaration, or another error that the parse or resolve goes on past turns passes off only there, #457).

    One function writes `CheckStart`'s check inputs whole, so a project-wide input added later is covered.

  A module is fresh only when its whole key is unchanged. A module the store holds no ended check for is never fresh. A changed module list, or changed options, empties the store. No places digest exists, and the facts digest decides nothing in the store: the facts-only early cutoff waits for #454, position-independent handles.
- **A re-check is one run in the common case, and at most two.**
  - The reach part picks the compiled set before the run: the edited modules and every module that reaches one.
  - The order task makes every project-level decision over every module, kept or compiled: the entry plan (a kept module's `main` counts), the name ids, the cycle check and the outcome's refusal. The store gives it each kept module's recorded task states.
  - If a kept module's order part differs from what it was checked under, the run ends at the order with nothing published, and is done once more with those modules, and every module that reaches them, added to the set.

  This costs something, accepted until #454: an edit to a widely reached module re-checks all its namers. An edit that breaks a module or mends it costs the same as any other edit of that module, since no other module's order part changes (#457). A name that the resolve refuses breaks only its own module in the same way, and the module records what that name was looked up as, so the edit that adds it checks the module again. A kept module keeps its findings, needless `try`s and discarded results included. The broken modules and those that reach them are checked but not lowered, and the audits of unused declarations, which judge the whole program, report nothing while any error stands.
- **Diagnostics.** A fresh module is not re-run, and its kept diagnostics are merged with the new lists. The earliest-phase filter (`keepEarliestErrors`) is project-wide, so it is applied again over the merged lists. The server's diagnostics are exactly what `maxon check` prints for the same texts with the same options. There is one check path, with no single-buffer fast check beside it.
- **`Compile` compiles a set of modules.** Today the frozen prefix is positional: in the driver (`slotOf` is `m - first`, with about 21 direct `first` comparisons in `graph.maxon`, `cache.maxon` and `tasks.maxon`) and in `ast` (`sealProject` in `ast/state.maxon`; `baseOf` with `baseTypes(firstSlot)` in `ast/project.maxon`). That becomes one notion: `Compile` holds its compiled set, "every module from `first` on" is one case of it, and every site goes through one predicate. The server has no second scheduler path.
- **The scheduler entry.** A re-check enters through the same entry as `check`, with `keepsRunning`, and returns a frozen snapshot. A newer `didChange` supersedes a running check, and a result for a superseded version is dropped (gopls: immutable snapshots, overlays, stale results dropped).
- **The snapshot.** `startCompile` is the one entry. With `keepsRunning`, its `CompileEnd` carries the frozen snapshot, so the server needs no second entry and no new `Goal`.

**`project.SourceFiles` is a type with two explicit modes.** "Memory is the whole project" is the mode of single-file programs, `fix` and the test runners. "Memory lies over the disk" is the server's mode, so every open buffer reads as unsaved (#48). The mode is chosen at one constructor, and `listDirectory` matches on it.

**One file stamp decides "changed since read"** for both the relay's slot and an unopened source file. It tells a same-size replacement within one second apart (#296).

**The JSON-RPC core.** `maxon-bin/jsonrpc/` holds message parsing and serialisation, the error codes, the request/notification split, and one method registry that both `initialize`'s capabilities and the dispatcher read. It imports no compiler module, and the MCP server (#407) builds on it. The Content-Length framing is `stdlib/system/stream/contentLengthFrame.maxon`.

**`maxon-bin/lsp/`** declares its interface to the compiler, "check these texts, return a frozen snapshot", and `driver` implements it. `driver.run` dispatches `lsp`. It holds:
- the session loop, open documents and their versions, UTF-16 positions and diagnostic publishing;
- `codeAction` quick fixes and fix-all. Fix-all applies only the fixes that are the only change, and those are the quick fixes marked preferred (Design-fix);
- definition, hover (#338: a type argument resolved with its enclosing type or extension as the site), documentSymbol, foldingRange, linkedEditingRange, rename, semanticTokens, completion and formatting;
- the `maxon/*` extensions that the shipped clients call.

**The relay.** It spawns the checkout's slot compiler as a child and replays the session to it.
- A busy spawn is the typed `SubprocessError.busy` case. The relay re-checks it through one attach door, on a timer driven by `Directory`'s doubling pause. It never latches the busy state, sets no give-up bound, and re-checks even an unreadable slot (#291, #303, #304).
- One capped child-stderr retention type lives in `stdlib/system/subprocess` (#215). Any existing copy in the driver's runners goes through it.

**The command is `maxon lsp`,** with no `lsp-server` spelling, alias or dedicated refusal.

**Alternatives rejected:**
- *Port the old lexer-based server.* It would rebuild the #165 class and a second model of the language.
- *Re-check everything on each edit.* That leaves out #405's missing piece.
- *Put the server in `driver`.* MCP could not reuse the core.
- *A child `maxon check` per edit.*

## 3a. The session loop owns every wait (#550)

**Who takes events.** Only the session loop's `nextEvent` takes an event of a check, a run, a speculation or a generate, plus `stopWork` once the session is ending. No handler waits for one.

**Notifications never wait.** A project file whose run needs its project-file check enters the run's `awaitingCheck` stage. A trust change asks each run to stop, and does not wait for the ends.

**A request that needs its project's current snapshot, or its project file's first run, is parked.** It is answered later through #520's deferred reply. After every event, the loop advances in this order:
1. waiting runs;
2. parked requests, in park order;
3. `startDue`.

A parked request is answered:
- when its document's project is settled;
- with `-32801` (ContentModified) if its document's version changed or it closed while parked. Superseded checks are stopped, so no snapshot of that text will exist;
- with `-32800` if the session ends first.

Completion's speculation is answered when the loop takes its end in, or with `-32801` if a change stops it.

**Settled is one predicate.** A project is settled when it is not checking, not due, has a snapshot, and no file its last check read has moved. Requests, `maxon/listProjects` and waiting runs all read it.

**One run per project-file path at a time**, counting a run that is still ending.

**Prior art.**
- gopls never blocks its reader, and its notifications only update the session and schedule diagnosis. Adopted.
- gopls answers requests in arrival order. Departed from: this defect is one project's wait delaying another's answer, so answers go by readiness.
- gopls answers on the arrival snapshot. Departed from: superseded checks are stopped, so the answer is ContentModified, as rust-analyzer does.
- The old compiler ran `.maxproj` off the loop. Adopted. Its answers from stale facts stay refused (#405).

A handler may still await a bounded question to the disk record's service (#520). `$/cancelRequest` is separate work.

## 4. Blast radius

The implementers' partition (disjoint):

- **A, the cache** (opus):
  - `maxon-bin/driver/` (executor, graph, compile, `tasks.maxon`, `cache.maxon`, and a store file);
  - `maxon-bin/ast/state.maxon` and `maxon-bin/ast/project.maxon`;
  - `maxon-bin/project/project.maxon` (the two modes);
  - the file stamp;
  - the edit-sequence re-check `.maxtest` in `maxon-bin/driver/`.
- **B, the RPC core** (sonnet): `stdlib/system/stream/contentLengthFrame.maxon` (no `files.txt` line: that list holds only conversions), and `maxon-bin/jsonrpc/`.
- **C, the server** (opus): `maxon-bin/lsp/` (not the relay), plus the `lsp` row in `maxon-bin/commandline/` and its dispatch arm in `driver.maxon`. C works after A and B.
- **D, the relay** (opus): `maxon-bin/lsp/relay*`, plus the capped retention type in `stdlib/system/subprocess/` and the driver runner that goes through it.
- **E, the corpus** (sonnet):
  - `tests/lsp/` and its harness, converted;
  - in `maxon-bin/driver/test.maxon`, one function that takes a directory of a corpus root and returns its role, from a closed set:
    - programs;
    - projects (`modules`);
    - benchmarks (`bench`);
    - own project (a `.maxproj` at its top, as in `tests/lsp`);
    - hidden (a name starting with `.`).

    Four sites match on the role, with no default arm: `collectPrograms`, `corpusRootOfDirectory`, `runTests`, and the walker site in `driver/rewrite.maxon`.
- **F, the docs and clients** (sonnet):
  - the `docs/` sources, `README.md` and the hand-written `editor.md` and `later-releases.md`, followed by the site sync;
  - `claude-code-plugin/`, `.claude-plugin/marketplace.json`, `scripts/extension-release-gate.sh` and the other `lsp-server` occurrences (but not `vscode-extension/`, the released sections of `RELEASE_NOTES.md`, or the 0.6.0 blog and release-notes pages);
  - deleting any `scripts/*lsp*.py` that the corpus makes redundant.
- **After #448 lands, rebased on it:**
  - the `maxon test tests/lsp` gate step, in `gate/suites/suites.maxon`, `gate/check/focused.maxon` and `focused.maxtest`. Its rule is `Rule.when` on the front end plus `maxon-bin/lsp/`, `maxon-bin/jsonrpc/`, `maxon-bin/driver/`, `maxon-bin/project/`, `stdlib/system/stream/`, `stdlib/system/subprocess/` and `tests/lsp/`;
  - in `docs/COMPILER.md`, the layer list, the cache's description, and the framing file's path.

## 5. Obligations

- The server is portable Maxon, with no target-specific code.
- No new error code is expected.
- No `runtime/` change.
- A new `stdlib/` file is hand-written and graduated, with its `files.txt` line.
- `maxon-bin/` changes, so the landing times the self-compile.
- No `RELEASE_NOTES.md` entry: 0.6.0 shipped without a language server.
- `docs/CLI_REFERENCE.md` owns the command.

## 6. Candidate acceptance

Each case is red today, because `maxon lsp` is an unknown command or the module does not exist.

- `tests/lsp/`, converted from `385da0e54d^`. Every old case is converted and green, or is named in the corpus notes with the issue that owns it:
  - scriptlib: #423;
  - lint: #414;
  - lexical-model cases: each replaced by a case under the rule for a buffer that does not parse.

  #71's root-only case is converted to be root-proof, or names the issue that owns it.
- The edit-sequence re-check test. Each step's diagnostics equal those of a fresh check. The steps are:
  - a body edit, a signature edit and a generic-body edit;
  - a parse error, then its fix;
  - a file added and a file removed;
  - a module added;
  - a body edit that flips `diverges`;
  - a body edit that flips a keeps or stores fact;
  - an edit that adds a node above a function with a default;
  - a body edit that changes none of these;
  - a syntax error introduced, then fixed, in a module that K does not reach, where K has a finding from the value-following passes;
  - a second `main` added, then removed, in an unrelated module;
  - an edit to the low module's body and a check, then an edit to the top module and a check (the middle module is not kept from before the first edit);
  - a name-id step, only if the server's check can enable the debug stream.

  Every step asserts two things: its diagnostics equal a fresh check's, and the re-checked set is exactly the edited modules and the modules that reach them. A module that does not reach the edited one is not re-checked.
- New cases:
  - #48: two unsaved buffers, one naming what only the other declares.
  - #165: an `end 'c'` label around a character literal `'c'`.
  - An empty answer inside a refused body.
  - Completion after a bare `x.`.
- `maxon help lsp`.
- The landing closes #405, #338 and #291.

## 7. Staging

ONE `/land`, with the full method set and the relay.

## 8. Open questions

None. Rev 2 records the ruling on rev 1.

## 9. Amendments

- 2026-12-05, rev 2: approved with these changes:
  - staleness by digests;
  - diagnostics kept per module, equal to `maxon check`'s;
  - `Compile` over a set;
  - `SourceFiles` with two modes;
  - the rule for a buffer that does not parse, and completion by placeholder;
  - handle stability;
  - the framing in `stdlib/system/stream`;
  - one file stamp;
  - the command `maxon lsp` only;
  - the corpus predicate;
  - the gate and `COMPILER.md` edits after #448.
- 2026-12-05, rev 3: the confirmation scout found two things. `shown` omits facts that callers read from non-generic bodies (diverges, alwaysThrows, keeps and stores, waits, lendsPlace). A body edit renumbers handles and node ids that other modules keep. The design now defines what another module reads as one exported digest in `ast`, made of facts and places (#453, which lands first and is shared with the disk cache). A re-check is at most two runs. The old rule \"a body edit re-checks its own module only\" and the handle-stability premise are withdrawn. The walker asks one function for a directory's role, in place of a predicate.
- 2026-12-05, rev 4: the store does not use the exported-digest cutoff. Freshness is one key with a reach part, shared with `checkedKey`, and an order part, made from `CheckStart`'s inputs written whole. A re-check is one run, or two when the order finds a kept module's order part changed. The facts-only cutoff returns with #454.
- 2026-12-10, rev 5: the one disk record (#537). The language server keeps one record of what it has read from the disk, and every disk read goes through it (section 3). Landing A, the record and the store's reads, is in effect at c881ca14. Landing B, placement and project-file rosters (#549), is in effect at 0e8550e6. Landing C, project-file inputs, is in effect at baf1aee2. The rev is complete.
- 2026-12-14, rev 6: the session loop owns every wait (#550, section 3a). A request that needs a check parks on it and gets a deferred reply, which amends #520's "a request waits for" its check.
- 2026-12-19, rev 7: when a project file runs again (#517, landed at 299f3eb7). This amends item 8 of section 3 and the session loop's order (section 3a):
  - **A run follows the disk, never an open buffer.**
  - **When a project file runs again:**
    - At a run's end, the record holds the readings taken then.
    - A text (`didOpen`, `didChange`) runs every project file that is unsettled, refused by the host, or moved.
    - Every other prompt only compares with the record, and waits while a run is in progress.
    - A run's end carries the files its chain ran (its lineage), so a chain of project files that write each other's inputs ends.
    - Before a run's first program starts, the idle files' records are read too, since a move while no program runs is the outside's.
    - A host refusal is retried at the next text only, not at `didChangeWatchedFiles`.
    - Refused: a limit on the count of runs, and a diagnostic for a project file that writes its own input.
  - **A runner ended from outside is the host's refusal, not a failure of the user's project.** This covers 0xC0000142 and 0xC000013A on Windows, and SIGKILL, SIGTERM, SIGHUP and SIGINT. It is judged in one place, `maxon-bin/target/exits.maxon`; a crash stays the project's.
  - **A captured run gets a console of its own, with no window** (`spawnTraceable` takes the platform options). Refused: changing how every child is created.
  - **Accepted limits**, documented in `docs/CLI_REFERENCE.md`:
    - an edit the watcher alone reports, made while a chain's last program runs, shows at the next text;
    - a project file whose program rewrites a declared input differently runs at every text;
    - a program that never ends holds kept notices until the next text.
  - **Open:** a failed run that declared no input leaves the server not knowing what it read. The answer planned is a declaration before the read (`Build.input(path)`), a language-library design of its own.
