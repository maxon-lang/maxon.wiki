# An edit of one body moves nothing that another module holds of its module (#454)
STATUS: accepted (2026-12-23); not on main. It lands after the 0.7.0 release branch is cut.
REV:    1
BASE:   117d8a3, tree clean, 2026-12-23

Belongs in: maxon-lang/maxon#454 (design). Amends the ruling on #453 (the checked key adds every reached module's
source digest) and extends #405's store-freshness ruling (wiki Design-language-server rev 4: "the facts-only cutoff returns with
#454"). It keeps #410's point 5 (the summary digests a copied leaf's spans), but the spans it digests are now relative to their
declaration. No maintainer approval is needed: no rule that programs meet changes. Every cached output stays byte for byte an
uncached build's, and the approved design page foresaw this cutoff.

Paths are under maxon-bin/.

## 0. What the measurement means (settled)

I built a copy of the base compiler (117d8a3) that prints each module's shown, facts and summary digests, and each leaf's IR
digest and debug digest. I built `maxon-bin` with it, then repeated the
build after one edit.

- **Default builds are defeated by text offsets, not node ids.**
  - Shown text: `Surface.addText` hashes each placed line's *module-wide byte offset* when spans are kept, and its line in the
    file otherwise (ast/surface.maxon:253-279, the `h.addCount(begin if keepsSpans ...)` at :276).
  - Leaves: the leaf digest hashes each copied leaf's absolute spans (driver/cache.maxon:591-594, `addLeafDebug` :615-640).
  - "driver a": driver's shown digest changed (6f655f... to 23452a...) and its facts did not. 1,393 of its 1,737 leaves'
    debug digests changed, and none of their IR digests did. Driver's shown text moves, so the root module gets no
    speculation, and that is why "driver a" checks 2.
- **"ast c", and "ast a" with --no-debug-info, are genuine.**
  - Both edit `sizedLimitOf` (ast/aliases.maxon:34-41). It is unexported, but its IR is in ast's leaf digest: it is a body
    another module may copy, reached from a shown leaf through `leafDigest`'s named loop (driver/cache.maxon:506-538).
  - With "ast c", shown and facts were unchanged, and the only leaf whose IR digest changed was `ast::sizedLimitOf`.
  - The string literal and the added statement change code that namers copy. They re-check 26 namers today, and they still
    must; with speculation that costs a whole second compile.
  - "ast c3" edits another function, at :333, that is no leaf, so it checks 1.
- **Checked states and the store are defeated by sources.** The checked key adds the source digest of every reached module
  (driver/cache.maxon:2289-2350: `checkedNameOf`, `addReach`). The store's reach part is the same function
  (driver/store.maxon:222-226, 586-595), and compiledMarks recompiles every reacher of a changed source (:541-551).
- **NodeIDs are flat in parse order, and the check appends nodes after all of them.**
  - The appends are at check/captures.maxon:32, check/expr.maxon:531, check/calls.maxon:359 and check/stmts.maxon:972ff.
  - docs/COMPILER.md:2616 says "nothing adds a node after the parse except resolution". That is stale (defect D1).

## 1. The decision

**One rule. A module's absolute positions and its unpublished numbering never leave it.**

- Everything another module holds of module M is one of three things:
  - a position relative to a declaration of M;
  - a handle or node from M's *early* range, which only M's early text and the summaries of the modules M names decide;
  - a digest that covers it.
- A namer is checked again only when one of these changed:
  - M's **interface digest**: the tokens of M's early text;
  - in a build, M's **summary**, which is position-free from now on (shown text, facts, leaf IR);
  - in the store, M's **facts digest**.

### 1.1 Positions: relative to a declaration (anchors)

- **The anchor.**
  - An *anchor* is the innermost member declaration that holds a position: a function or method (closures and nested code go
    to the declared function around them), a field, a case, a static `let` or a constant.
  - Its stable key is its kind, its qualified name and its ordinal among declarations of the same kind and name. This is
    rust-analyzer's AstId: kind, name and index (crates/span/src/ast_id.rs:1-21).
  - One new file, `ast/anchors.maxon`, gives `anchorOf(tree, offset or node)` and the module's anchor table (key → absolute
    start offset).
  - `anchorOf` panics on a position that lies in no anchor.
- **What leaves a module is (module path, anchor key, byte delta from the anchor's start).** This is rust-analyzer's
  `Span{range relative to anchor, anchor}` (crates/span/src/lib.rs:74-86). The kinds:
  - IR spans: `SpanOrigin` (ir/spans.maxon:37-44) gains the anchor, and the span's 32-bit offset is the delta. `ownSpan`
    takes the anchor of `l.origin` or of the stored code being lowered, so no per-span search is made.
  - Placed lines in the shown text: `Surface.addText` hashes (anchor key, line start minus anchor start) for each placed line,
    in every build, in place of the offset or the line in the file.
  - Code that names a place, through two new IR operations (one row each in ir/ops.tsv, generated):
    - `placeText(place, form)`, which replaces the literal location string of `visitPanicExpr` (ir/lower_expr.maxon:673-679)
      and the `--sanitize` statement location (`ast.columnLocation`, ast/positions.maxon:261);
    - `placeLine(place)`, which replaces the `konst` of `callerLineReg` (ir/lower_expr.maxon:1341-1345).
    - The IR printer prints a place symbolically, so the leaf digest is position-free with no special case.
    - A test's report (ir/try.maxon:152-163) stays absolute: a test is never copied.
- **Absolute positions are computed only from the anchor's own module, at the link and at sidecar writing.**
  - Every unit carries its module's anchor table, written at its emit; the runtime shell's entry carries it too.
  - The link materialises each distinct place once, as a datum with its line word and its "file:line" or "file:line:col"
    string. The line comes through the one door the sidecar already uses: `SourcePlace.at` (backend/sidecar.maxon:163-183),
    over the current tree or the `ShellSources`.
  - `placeText` refers to the string. `placeLine` loads the word, or is an immediate in the anchor module's own unit.
  - The sidecar resolves each row as anchor start plus delta.
  - `interp` evaluates both operations through the same door.
  - This holds on x64, arm64 and wasm alike.
- **Speculation is not taken for an edit of copied code.**
  - The speculation record also holds, for each function whose IR the leaf digest named, its anchor key and the digest of
    its text.
  - The order recomputes these from the current tree. Where one differs or is missing, it takes no speculation, so the
    namers are checked once instead of the compile being done twice.
  - Without this, every edit of a copied body would become a misprediction once the shown text stops moving. "ast a" would
    go from 15 s to the 21 s of "ast c".

### 1.2 Nodes, lists, strings, handles and locals: the early range first

- **The parser defers the body of every function that is not early.**
  - The skip is the one error recovery already makes (`readsBody`, syntax/parser.maxon:568-581; parseFuncBody,
    syntax/parser_gen.maxon:1583-1603).
  - When the top level is parsed, the deferred bodies are parsed in text order. Their records, list words and strings come
    after every early one, and the FuncDecl's body is set then.
  - A body is *early* when its function:
    - has type parameters, or stands in a type that has them;
    - stands in an interface or an extension;
    - has a lazy parameter or a vector in its signature;
    - or has a body of one statement that starts with `return`.
  - Every header, signature, default, field, case, constant and closer is early.
  - The tree records `earlyNodes`, `earlyLists` and `earlyStrings`, the limits of the early range.
  - The skip must not rescan tokens: the lexer records the Dedent that closes each Indent.
  - A formatting or layout-only parse stays in line, since nothing keys on its numbering.
  - A non-recovering parse reports exactly the errors an in-line parse reports. The tests/errors corpus holds this.
- **The interface digest.** The parse makes the digest of the early tokens: their kinds and texts, in file order, with no
  position, comment or whitespace. This is Swift's interface hash. It is kept as `Module.interfaceDigest`, beside
  `sourceDigest`.
- **The bodies stage makes everything published before anything else.**
  - The bodies stage visits early code first: type bodies (with field defaults and conformance), every function's parameter
    defaults, then the early bodies. The other bodies come after.
  - One helper decides this order, and check/bodies.maxon:3-18 and check/ownership.maxon (`checkIfDeclaredOwn`) iterate
    through it.
  - So the closure, behaviour and enum-lookup FuncIDs, the merged await types, the LocalIDs (`valueLocals` of defaults
    included, check/functions.maxon:80-83) and the appended nodes of early code are numbered first.
  - `$fnN` and `$whenN` count within their enclosing function (check/functions.maxon:85-93), so they are stable already.
  - The diagnostics are sorted (driver/driver.maxon:961), so the order is unseen.
- **Functions' node ranges.**
  - FuncEntry/FuncDecl gain the body's range, `bodyFirst..bodyLast`.
  - One helper, `ast.parsedNodesOf(entry)`, gives the header range and the body range. Every `nodeID..endNode` walk goes
    through it: check/fixes.maxon:395, 996; check/flagflow.maxon:132, 368; check/reads.maxon:128; check/owners.maxon:432;
    check/fixedarrays.maxon:150; check/memberbounds.maxon:85; and the whole-tree and holes walks in ast/exports.maxon
    (`LeftBody`, `holdsAny` :241-248).
  - A hole (`KeptParts`) is now the tail range of the deferred bodies, which also makes the state smaller.
- **What each kind of value that leaves a module becomes.**
  - NodeID, list word, string index: early, so stable under any body edit.
  - Declare-stage FuncID/TypeID: unchanged.
  - Bodies-stage FuncID/TypeID: those of early code are numbered first.
  - Lower-stage handles: never copied (`stableCallee`, opt/inline.maxon:52-54).
  - LocalID: those of early code first; `valueLocals` is read live (ir/lowerer.maxon:553-561), never stored by a reader.
  - Tuple brand: its node is a type written in a signature (ast/types.maxon:2596-2602), so early.
  - `$fnN`/`$whenN`: per function.
  - Text offset or line: an anchor plus a delta.
  - Diagnostic sited in another module: see 1.3.
- **Coverage of what a namer's check reads.**
  - `Typing.defaultKeeps` moves into `CallFacts`, beside `defaultLends`, with a `keys` row in driver/cache.tsv, so the
    generated facts digest covers it.
  - It is read across modules (check/ownership_defaults.maxon:95-101) but is not digested: ast/digests.maxon:8-26 digests
    `typing.facts` alone (defect D2, latent).
  - The rule: everything a namer's check reads of M that M's text does not show lives in `FuncFacts`, the inferred parameter
    flags or `CallFacts`.

### 1.3 Keys

- **One reach function.** `addReach(names, p, m, inputs: ReachInputs)` adds, for m and every module it reaches, its path, its
  index and its `ReachInputs`: the interface digest, plus the facts digest where the caller gives one.
- **The build's checked key** is the unit key, then the kept places, then `addReach` with the interface digests alone.
  - The unit key already holds the summaries of the modules m's stages read, each folding the summaries of those it reads
    (`addNamedSummaries`, driver/cache.maxon:877). Those carry the facts and the leaf IR.
  - The interface digest is known at the order, since the parse has run, so no source digest stays in the checked key.
- **The store's freshness.** A module is fresh when its check ran whole, its order part is unchanged, and the reach part over
  `ReachInputs` is unchanged, with interface and facts for every reached module. The steps:
  - The load compiles the edited modules, the added ones and those that are stale by order, as today. It keeps their
    reachers.
  - At the order, a compiled module whose interface digest differs from the one its kept reachers were checked under ends
    the run, like an order-part change (driver/tasks.maxon:1735-1745).
  - At the end of its verify, a compiled module whose facts digest differs from the stored one ends the run likewise. The
    store computes the facts and shown digests for every module it compiles (today they are gated at driver/tasks.maxon:1189,
    1311 and 1321-1327).
  - The store then checks once more, with those modules' kept reachers compiled (`addReachers`, driver/store.maxon:600-617).
    The module whose verify found the change may keep its run, which ended whole.
  - A re-check is still one compile or two. `Snapshot.rechecked` is every module compiled over both.
  - There is no race. Each comparison is between two digests within one compile, not a look at an instant.
- **Kept diagnostics.** A kept module whose kept diagnostics are sited in another module is also keyed on that module's
  source digest. This rule is exact and cheap: a module with errors keeps no build entry and no state, and errors are
  transient in the store.
- **No interface digest in the summary.** Adding a private function would then remake namers' entries, which link by link
  name and need nothing.

### 1.4 Why a stale fact cannot be read

1. **By construction.**
   - The early range and the early bodies-stage products are a function of the interface tokens and of the summaries of the
     modules M names.
   - The checked key and the store's reach part hold exactly those.
   - Positions held outside M are relative, and they are resolved from M's current unit or tree.
2. **Doors that panic.**
   - The verify asserts that `readsBodyAcross(f)` (ast/exports.maxon:10-14) and `copiesBody(f)` (ast/surface.maxon:390-399)
     imply that f is early.
   - `enterBody` (ast/exports.maxon:27) keeps its refusal.
   - `enterExpr` asserts that the node is below `earlyNodes`.
   - `anchorOf` panics outside an anchor.
3. **A generated audit.**
   - Every NodeID and LocalID field of a stored checked-state record gets a cache.tsv row naming whose it is: its own module,
     or the module of a named field or handle. Generation fails on an unclassified field, as a `digest` row fails on a
     position today.
   - The generated writer panics, naming the field, on a foreign node at or past its module's `earlyNodes`.
   - It panics likewise on a foreign local past that module's published locals, and on a foreign bodies-stage handle past its
     published bodies count.
   - The store runs the same audit over each module it concludes, under the option its tests set.
4. **`--verify-cache`.** It compares remade states with restored ones byte for byte. cachetest runs it, and so does the fuzz
   lane's warm build after the edits below.

## 2. Refused

- **Refused:** declaration-relative NodeIDs everywhere (option A). Every dense table indexed by node (`NodeTypes`, the typing
  arrays) would need a two-level index on every access, against the CPU-cache design, across about 2,900 lines.
- **Refused:** converting at the doors (option B). A namer stores another module's nodes in many typed fields, not only at
  `enterBody`/`enterExpr`: instance FuncEntries (nodeID, bodyRef, endNode), `CallInfo.paramSpecs`, StoredCode, DefaultSite,
  KeptValue, tuple brands and `nodeWideKey` maps. Each would need a relative form and a conversion, and the store's in-memory
  states would need it at every reuse.
- **Refused:** renumbering after the parse. It is a second pass over every record and list word of every module on every
  build, and a remap of side tables the generator does not own (`grouped`, `nameUses`, `refusedBodies`, `Module.decls`).
- **Refused:** deferring whole declarations. A plain function's header and defaults are read by its callers in other modules
  and would move.
- **Refused:** lines per file, which is Go's choice.
  - Go keys a dependent's compile on each import's export-data content ID
    (Go src/cmd/go/internal/work/exec.go:390).
  - Export data writes a position as its file base plus an absolute line and column
    (Go src/cmd/compile/internal/noder/writer.go:394-407).
  - So in Go, a line added in a body moves every later position of that file, and dependents rebuild. Maxon's namers are 26
    to 29 modules, and its link already resolves positions from the current trees for the sidecar.
- **Refused:** place symbols that the owning module's unit defines. The owner would have to predict every place another
  module's copy names, including generic bodies it never lowers. The link materialises what is referenced instead.
- **Refused:** the interface digest in the summary (see 1.3).
- **Refused:** shown text in the store's inputs. Its tokens are part of the interface, and hiding is the build cache's
  approximation, not a visibility rule.
- **Refused:** a store that decides freshness before the compile from sources, which is today's rule and the issue.
- **Refused:** re-lowering a namer without re-checking it when only copied code changed. The namer's own private bodies are
  holes in its state. That is a new task, not part of #454.

## 3. Sources read

- **rust-analyzer**
  - AstId by kind, name and index, so that item ids survive body edits (crates/span/src/ast_id.rs:1-21).
  - Spans relative to an anchor "for incrementality" (crates/span/src/lib.rs:74-86).
  - Adopted: the anchor key and relative spans.
  - Departed from: Maxon keeps one flat node arena per module and numbers what crosses first, rather than an arena per body,
    because its tables are dense arrays indexed by node.
- **Go**
  - Read: exec.go:390 and writer.go:394-407, cited in section 2.
  - Adopted: keying dependents on what was exported, not on source.
  - Departed from: positions relative to a declaration rather than to a file (section 2).
- **The old compiler (3837104a4e)**
  - It cached the library per file digest (`Compiler/LibraryCacheFormat.maxon`, `SharedLibraryCache.maxon`).
  - Its language server re-checked the project whole per burst of keystrokes (`Compiler/Lsp/LspProjectCheck.maxon:1`).
  - There is no cross-module cutoff in it to adopt.
- **Swift (from memory, not read)**
  - Adopted: an interface hash over the tokens outside non-inlinable bodies.
  - The inspirations table should gain the row "Build cache early cutoff, published numbering → rust-analyzer AstId and
    anchored spans; Swift interface hash".

## 4. Targets

Base: 117d8a3, 4 cores, best of 3, default options.

Each edit is of one function body, from the original state: a, a neutral statement on its own line; b, the same on an existing line; c, a
same-length literal; c2, a longer literal; c3, a same-length literal in a body no module copies; d, a comment line; e, a statement in the
module's last function. f, g and h time an edit of `driver` after an earlier edit and build, or alone.

| edit | today | target |
|---|---|---|
| table a, b, d, c2 | 29 checked, 13.3-15.8 s | 1 (about 3 s, like "table c") |
| table c, ast c3 | 1 | 1 |
| table e (a leaf) | 29, compile done twice, 16.1 s | 29, one compile |
| ast a, b, c2 (`sizedLimitOf`, copied) | 26 | 26, one compile (genuine) |
| ast c | 26, done twice, 21.4 s | 26, one compile |
| ast e | 26, done twice, 18.6 s | 26, one compile |
| ast d | 26 | 26 with debug info, since the copied body's lines moved; 1 with --no-debug-info (1 today) |
| g: driver a | 2, 7.75 s | 1 |
| f, h (ast c or table a, then driver a) | 2 | 1 |
| h: table c, then driver a | 28, 10.5 s | 1 |
| h: ast c3, then driver a | 25, 10.1 s | 1 |
| --no-debug-info: table a, d; ast d | 1 | 1 |
| --no-debug-info: ast a | 26 | 26, one compile |
| store: table a-e | 29 | 1 |
| store: ast a-e | 26 | 1 |
| store: driver a, alone or after ast a | 2 | 1 |

- An edit that changes a fact costs two store compiles, as at the store's order today.
- The clean build is no slower. Base: C2 9959 ms, cached 4939 ms, peak 1445.1 MB,
  growth g 2.022.
- The added work: one O(1) skip per deferred body, one hash of the early tokens, a place table per unit, and the audit inline
  in the writers. The places' line lookups move from the lowering to the link.
- The landing's self compile time must stay within the base rows' spread on every figure.

## 5. Acceptance cases that fail today

- **driver/store.maxtest:230** is renamed "...the edited modules, and those that reach one whose interface or facts changed,
  as a fresh check reports".
  - :233 "a body edit", :251 "a body edit that changes no fact" and :256 "an edit of the low module" expect [low]. Today they
    get "",low,mid,top: the reach part holds sources.
  - :247-249 (diverges, keeps/stores) and :250 (a node added above a function with a default, which adds a declaration, so
    the interface changes) keep lowAndUp.
  - The cases at :284-383 (",k" → "k" for body edits of k) and driver/storenames.maxtest are re-derived by the same rule.
  - This is a correction, not a weakening. The old expectation pinned the cost #405 accepted "until #454" (Design-language-
    server rev 4). Every step still holds its diagnostics to a fresh check's, which is the behaviour.
- **driver/cache.maxtest:1407.** The edit "a comment above a generic function that top has an instance of" flips to
  remakesTop: false.
  - Today the generic's placed offsets move, so top is remade.
  - Correction: top's copy now reads its panic line at the link. The case still compares outputs.
- **New, driver/cache.maxtest: debug info and an uncopied body.** In a build that writes debug info, a statement and a line
  added to a body no other module copies, above a generic and a defaulted function that top copies, lowers base alone. The
  executable, its sidecar and the panic line top's copy prints equal the clean build's. Today 2 are lowered, because the
  shown offsets move (ast/surface.maxon:276).
- **New, driver/cache.maxtest: a same-length edit of a leaf.** Such an edit of a leaf that top copies runs one compile
  (`compilesIn` == 1). Today it is speculated, mispredicted and done again.
- **New, driver/cache.maxtest: restore after a private edit.**
  - With low, mid and top: a body edit of low that adds nodes, then a build, then an edit of top, then a build. The second
    build lowers top alone, and mid is restored.
  - Today it lowers 2, because mid's checked key holds low's source (driver/cache.maxon:2340-2350).
  - This flips the #453 cachetest intent "the middle module's state must not be restored from before the first edit" to
    "is restored, and equals the clean build". The edit now moves nothing that mid holds.
- **New, tools/gate/cachetest.** A warm build after a line is added above an inlined leaf of a dependency lowers the edited
  module alone, and its sidecar equals the cold build's. This extends #410's case. The existing `leafNodesMoved` cases
  (tools/gate/cachetest/cachetest.maxon:458-517) stay as the correctness net.
- **Fuzz (`fuzz --modules --native`).** None of today's edits adds a node or a line, or changes only a string or a comment
  (fuzz/moduleedits.maxon:41-53).
  - Add `shiftedLines`: a statement on its own line in a private body, above a copied function that prints `__line__` (a
    `placeLine`), so the output changes.
  - Add `addedNodes` (`+ 0`, with output unchanged), `changedString` and `addedComment`.
  - Add a second sequential edit and build in each seed.
  - Every warm build runs `--verify-cache`.
  - The lane's "behaves differently" check exempts `addedNodes`, which is held to byte equality instead.
  - These pass today, vacuously: no state is reused across a source change.
  - **Mutation gate:** the new checked key with the parse order left in line must fail them, as must place texts left
    absolute.

## 6. One landing, in four pieces

The pieces can all be written in parallel, so by the rule this is one landing. Piece A alone is green and brings the build
cutoff.

- **A, positions.**
  - Area: ast/anchors.maxon (new); ast/surface.maxon; ast/positions.maxon; ir/spans.maxon; ir/ops.tsv with its generated
    files; ir/lower_expr.maxon; ir/lowerer.maxon; the IR printer and ir/fingerprint.maxon; interp/; backend/ (units,
    unitfile, linker, sidecar, the x64, arm64 and wasm emission of the two operations).
  - Also driver/cache.maxon: the speculation record, `readSpeculation`/`writeSpeculation`, the speculate branch of
    `planModules`, and `leafDigest` naming its anchors.
  - It starts at once. Its IR interface (the operations and `SpanOrigin`) is fixed first, so that the backend and the driver
    can proceed in parallel.
- **B, early numbering.**
  - Area: syntax/parser.maxon (the deferral); the lexer's Dedent record; ast/tree.maxon (early limits, interface digest);
    ast/decls and ast/types.maxon (FuncDecl/FuncEntry body range); ast/exports.maxon (holes, doors, verify asserts);
    ast/extents, namesites and points; check/bodies.maxon; check/ownership.maxon; the eight range walks in check/.
  - Also `defaultKeeps` into `CallFacts`: ast/tables.maxon, ast/digests.maxon, check/ownership_defaults.maxon and the
    driver/cache.tsv `keys` row.
  - It starts at once.
- **C, keys and store.**
  - Area: driver/cache.maxon (`checkedKeyBase`, `checkedNameOf`, `addReach`, `ReachInputs`); driver/store.maxon;
    driver/tasks.maxon (the store's digests, the mid-compile end); lsp/checker.maxon (`rechecked`); the audit in
    tools/gen/cache with its driver/cache.tsv classification rows and the generated cache_gen files.
  - It starts at once on the store's flow, and takes B's `earlyNodes` and interface digest when B fixes them.
- **D, tests, fuzz and docs.**
  - Area: driver/store.maxtest, driver/storenames.maxtest, driver/cache.maxtest, tools/gate/cachetest,
    fuzz/moduleedits.maxon, fuzz/modules.maxon, driver/fuzzmodules.maxon.
  - Docs: docs/COMPILER.md ("The modules phase" with D1 fixed, "Build cache", "The language server", the IR's place
    operations), and docs/CLI_REFERENCE.md if the `--emit-ir` text changes.
  - It is written against A to C and run last.
- **Shared files.**
  - driver/cache.maxon: A owns the speculation functions, C owns the key functions.
  - driver/cache.tsv: B owns the `keys` row, C owns the audit rows.

## 7. The wiki must now say

**Design-language-server (rev 5).**

- Freshness is the reach part over each reached module's interface and facts digests, plus the order part.
- A compiled module whose interface (at the order) or facts (at its verify) changed ends the run, and the store checks again
  with its reachers.
- A kept module whose diagnostics are sited in another module is keyed on that module's source.
- The edit-sequence test asserts that the re-checked set is the edited modules and the reachers of those whose interface or
  facts changed.

**Design-BuildCache.**

- The checked key is the unit key, plus the kept places, plus the reach part over interface digests.
- Positions that leave a module are an anchor and a delta, resolved at the link and the sidecar.
- Speculation is skipped where a copied function's text changed.

**Design-debug-info-by-default, point 5.** The spans the leaf digest covers are relative to their anchor.

**#454's design page** (or the issue): sections 1-5 above.

## 8. Assumed, not read

- That the backend's string literal can be a datum the link materialises with the same layout. Read the emission of `strReg`
  data.
- That a namer's checked state holds no other module's node or local beyond the fields listed in the #454 survey. The
  generated audit decides this, and a field it trips on is fixed in this landing.
- That the compile's parse runs no layout rule whose state a deferred body would perturb. (#714 put layout in fmt, but its
  text was not read.)
- That `ast.reachOf` is covered by the unit key's folded summaries, or by the shown text of modules named only through
  typealiases (driver/cache.maxon:877 was not traced).
- That the bodies stage depends on no order beyond numbering. The diagnostics are sorted, but the "refused at its first"
  bookkeeping is not traced.
- Swift's interface hash, recalled from memory.

## 9. Defects met

- **D1.** docs/COMPILER.md:2616 says only resolution adds nodes after the parse. The check appends them too: check/captures.maxon:32,
  check/expr.maxon:531, check/calls.maxon:359, check/stmts.maxon:972ff, check/destructure.maxon:99-312. Fixed in D's docs.
- **D2.** `Typing.defaultKeeps` (ast/tables.maxon:1325-1327) is read across modules (check/ownership_defaults.maxon:95-101) but is
  outside the facts digest (ast/digests.maxon:8-26). It is covered today only because it derives from shown text and facts;
  no stale read was demonstrated. Fixed in B by moving it into `CallFacts`.
- **Survey correction (no defect).** `RequireTerm.line` is the ordinal of a `requires` line, not a source line
  (ast/types.maxon:1001-1003), so it is position-free.

