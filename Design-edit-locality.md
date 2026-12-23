# What another module holds of a module does not move when one of its bodies is edited
STATUS: APPROVED 2026-12-23, two landings: P, then K + C
REV:    3

Issue: maxon-lang/maxon#454.


It changes three earlier rulings:
- It amends the planner's ruling on #453, under which the checked key holds every reached module's source.
- It extends #405's ruling on the store's freshness (wiki Design-language-server rev 4: "the facts-only cutoff returns with
  #454").
- It keeps #410's point 5: spans stay in the summary, but relative to an anchor.

Conditions:
- It lands after the 0.7.0 release branch is cut.
- The clean build is judged by paired timings.
- The checked key stays SHA-256.
- The tests are cachetest and about 200 seeds of the modules lane; no full suite.
- Panic places, `__line__`, the sidecar, the profiler and the debugger give today's text on every target.

No maintainer approval is needed: no rule that programs meet changes, and every output is still byte for byte an uncached
build's.

Line numbers are at origin/main cf839764e unless a probe file is named. Paths are under maxon-bin/.

## 0. What is established

- **Measured at 117d8a3.** Default builds are defeated by debug positions, not node ids.
  - The shown text hashes each placed line's module-wide offset when spans are kept (ast/surface.maxon:276).
  - The leaf digest hashes absolute spans (driver/cache.maxon:615-640).
  - On "driver a", 1,393 of driver's 1,737 leaves changed only their debug digest.
  - The same edits with --no-debug-info check 1 module (table a, table d, ast d; measure-before.md). The code-visible
    positions alone, keyed by line in their file, already give the cutoff there.
- **"ast c" and "ast a" change copied code.** `sizedLimitOf` is in ast's leaf digest, so 26 re-checks there are genuine.
- **Checked states and the store key on every reached module's source** (driver/cache.maxon:2340-2350,
  driver/store.maxon:222-226).
- **The audit** (audit-fields.md) and the probes of rev 2 (probe-reading.md, probe-rev2.patch):
  - Stored states hold other modules' nodes only in a few known fields.
  - They also hold lower-stage handles in leaves, shape places in other modules' late lists, an absolute offset in
    `MemberRegionBound.written`, and positions inside diagnostic text and quick-fix edits.
  - Stages before the bodies read private bodies: diverges, alwaysThrows, CPU level, table flags, `takesCount`,
    `namesTables`.
  - K1 (proven by 4,001 corpus builds and maxon-bin identical) and K7 (83 of 75,956 leaf copies lost, code 8 KB smaller)
    hold.
  - A shape-index rebuild costs 1.7-3.4 ms.
  - An anchored brand fits in 7 + 13 + 15 of the 61 free bits.
  - A rough K1 + K4 + kept-reachers prototype ran 321 projects without a panic.
- **Deferring body parsing is withdrawn.** It changes the walks over a function's nodes, one of which would accept a
  missing return. It changes user-visible order in rename, rewrite and LSP blocks. It also leaves the other fields above
  open.

## 1. The rules

**R1. Only positions the code can see are keyed absolutely.**

A position of module M that another module's code or data can show at run time is part of M's summary as its line (and,
under `--sanitize`, column) in its file, as every `--no-debug-info` build already keys it. That covers panic texts,
`__line__`, sanitizer reports and test reports.

A position that only debug info shows is (module, anchor key, byte delta):
- the spans of IR, of inline sites and of the debug list;
- the shown text's placed lines, in a build that keeps spans.

The sidecar writer resolves it from M's current anchor table.

**R2. A stored state names no position of another module.**

A build's checked state and the store's kept home may name another module only by:
- a declare-stage handle or a `DeclRef`;
- a structural type whose every part its own slot holds;
- an anchored place, whose anchor is the module's declaration ordinal and member index and whose delta is a node or byte
  delta within that member.

It holds no other module's NodeID, list word, string index, LocalID, text offset, bodies- or lower-stage handle, or
shape place. A reader reads those at use, through the declare-stage handle, from the current products.

**R3. A namer depends on another module only through what that module publishes:**
- its **interface digest**: the token kinds and texts outside the bodies the module's `SurfaceDraft` omits
  (ast/surface.maxon:133-145, which keeps `requires` lines). It is made from the module's own parse.
- its **facts digest**, which must cover every product of a stage before the bodies that is derived from a private body:
  - `FuncFacts` (diverges, alwaysThrows, CPU level, table flags, `takesCount`, and the deferred-reply types since 15625e11);
  - the inferred parameter flags;
  - `CallFacts`, with `defaultKeeps` moved into it;
  - `namesTables` (resolve/resolve.maxon:645), which changes what declare runs. It goes into a generated module-level facts
    record. Decided: a fact.
- in a build, its **summary**.

## 2. Pieces

### P — relative debug positions (smaller design, first landing)

**Anchors (`ast/anchors.maxon`, new).**
- An anchor is every declaration the grammar puts in `Module.decls`: function, test, type, union, enum, constant,
  typealias, interface, extension.
- It is also every member that one holds: method, field, case, static `let`, an extension's typealias, an interface
  requirement.
- Its key is the kind, the qualified name and the ordinal among the same kind and name, as rust-analyzer's AstId has
  (ra/crates/span/src/ast_id.rs:1-21).
- The anchors are made by one `match` over `Decl` and over each kind's member lists, with no default arm, so a new
  declaration kind fails the build until it is anchored.
- `anchorOf` panics on a position in no anchor.
- A forgotten member kind falls to its enclosing anchor. That is sound for P, because the delta, hashed, then moves with
  any edit inside the enclosing anchor. R2 needs more (see K3).

**Spans.**
- `SpanOrigin` (ir/spans.maxon:37-44) carries the anchor key, and its offset is the delta.
- Each unit carries its module's anchor table, the runtime shell's included.
- The sidecar resolves rows as anchor start plus delta through `SourcePlace.at` (backend/sidecar.maxon:163-183).
- The shown text (ast/surface.maxon:276) hashes, for each placed line:
  - its line in its file, in every build;
  - in a build that keeps spans, also the anchor key and the delta.
- No new IR operation is needed, and nothing in the code changes. The panic texts stay absolute string literals, keyed by
  line (R1).

**Speculation.**
- The speculation record holds each function whose IR the leaf digest named, by anchor key, with the digest of its text.
- Where one changed, the module is not speculated, so the compile runs once instead of twice.

**Area.**
- ast/anchors.maxon (new), ast/surface.maxon (`addText`), ast/positions.maxon;
- ir/spans.maxon and the IR passes that make an origin (ir/lowerer.maxon, opt/inline.maxon copies);
- backend/unit.maxon, unitfile.maxon and sidecar.maxon;
- driver/cache.maxon (speculation, `leafDigest`).

**Rough size.** 800-1,200 lines. Risk is medium. The sidecar must stay byte-identical, but no code generation changes on
any target.

### K — no foreign position in stored state (with C, second landing)

The first step is K9. Its asserts find any field this list misses.

- **K9. Generation and panics.**
  - tools/gen/cache refuses a stored field typed NodeID, LocalID, Brand or `ast.TextOffset` without a classification row:
    `own`, `derived-entry zero` or `anchored`.
  - Every text offset in a stored record takes the typealias `ast.TextOffset`; a bare `diag.U32` field needs a `count`
    row.
  - The generated writers panic, naming the field, in three cases:
    - on another module's FuncID or nominal TypeID that is not declare-stage, judged by the handle's bits with no row;
    - on a node in a derived entry;
    - on a structural part that the slot does not hold.
  - The same writers run in audit mode, writing nothing, over the store's kept homes under the option its tests set
    (model: audit-instrument.patch).
- **K1. Derived entries hold no node.**
  - One constructor, `deriveEntry(origin)`, makes every entry built from another: `instantiateFunc` (ast/types.maxon:~3976),
    `sendStub` (~4734) and `adapterStub` (~4819).
  - It copies no `nodeID`, `endNode`, `bodyRef` or parameter `defaultExpr`.
  - `ParamSpec` gains a `hasDefault` bit of its own.
  - The copy into `CallInfo.paramSpecs` copies no `defaultExpr`.
  - Readers go through `ast.declNodeOf(f)` and `ast.defaultOf(p, callee, i)`, which read the origin. The probe proved this
    with every other read made to panic.
- **K2. `DefaultSite` and `KeptValue`.** Today they are {module, node}. They become {declare-stage handle, member index}.
- **K3. Tuple brands** (ast/types.maxon:2596-2602).
  - A brand names (module, anchor ordinal, node delta), in one encoding for signature types and body literals
    (check/brands.maxon:467). The encoder panics on overflow.
  - Under R2 an anchored place must lie in no private body other than its own member's. So `anchorOf` for a stored place
    panics where a body the surface omits lies between the anchor's start and the node. That catches a coarse anchor.
- **K4. Shapes.**
  - `adoptShape` (ast/types.maxon:1834-1844) adopts every structural part it names, transitively: a part held already
    costs one probe, and a missing one costs one entry copy.
  - The writer panics on a structural part its slot does not hold (program y1-parts; lsp's part held only in jsonrpc's late
    lists).
  - The store's transplant rebuilds each kept slot's index with `indexOwnShapes`, as the build's loader does. That costs
    1.7-3.4 ms.
- **K5. `MemberRegionBound.written`** becomes an anchored place, and the range test at check/memberbounds.maxon:167 becomes
  an anchor test.
- **K6. Diagnostics.**
  - A diagnostic's site, its text and its quick-fix edits may name another module's place only through one door, which
    records that module on the error:
    - text through `ast.placeText`, given a recorder (check/extensions.maxon:576-592 `memberLocation`, and the "as the call
      at path:line:col" texts, which do reach the store);
    - edits through `diag.Fix` built with the module (check/fixes.maxon:1521, E3221 and E3134).
  - The store keys a kept module on the source of every module it recorded.
  - At conclude, the store panics on a kept error whose site or fix edit lies in another module and is not recorded.
- **K7. Leaves.** `classify` (opt/inline.maxon:223-230) holds a leaf to `namesStableCallees`, inline-site callees included.
- **K8. `requireOneVersion`** (ast/state.maxon:630-647) compares the published inputs of R3, not version identity. It
  still panics where they differ.

**Rough size of K.** 1,200-1,800 lines, mostly routing about 230 reads to the K1 accessors, plus the generator. Risk is
medium. The prototype and K9's panics bound it.

### C — keys (with K)

- **One reach function.** `addReach(names, p, m, inputs)` adds, for m and every module it reaches, its path, its index,
  its interface digest and its outward digest.
  - In a build, the outward digest is the module's summary, as the plan knows it from an entry or a speculation. This also
    covers modules reached only through a typealias, which `ast.stageReads` cuts (ast/project.maxon:963-981), so no proof
    of the cut is needed.
  - In the store, the outward digest is the module's facts digest.
- **The store, step by step.**
  - The load compiles the edited modules and keeps their reachers.
  - At the order, an interface change ends the run.
  - At the end of a verify, a facts change ends the run.
  - A compiled module whose verify found errors has no facts digest, and counts as changed.
  - Then the store checks again with the reachers compiled. A re-check is one compile or two.
  - `Snapshot.rechecked` counts both compiles.
- **Area.** driver/cache.maxon (key functions), driver/store.maxon, driver/tasks.maxon (the store computes facts),
  lsp/checker.maxon.
- **Rough size.** 400-700 lines. Risk is medium.

### E — the defect of section 4

It is found here, so it is fixed in this landing, as its own piece.

### Later task: link-filled places

This is not part of #454. Making panic texts and `__line__` link-filled would also cut edits that move lines above copied
code that can panic. Its cost:
- data loads for the string's address and length, and for the line;
- a new opcode, opaque to folding (opt/fold.maxon:722-732), to the debug folds, to `--emit-ir` and to interp;
- a list in unitfile;
- link-time allocation on x64, arm64 and wasm, where wasm has no precedent.

Rough size: 1,500-2,500 lines, high risk. It is warranted only if P's measured cases show such edits to be common.

## 3. Refused

- **Refused:** deferring plain bodies at the parse (rev 1).
- **Refused:** numbering private bodies after the parse, or in a second arena. Both break contiguous node walks (one of
  them a soundness hole at ast/flow.maxon:110), change user-visible order, and still leave R2's other fields open.
- **Refused:** re-reading foreign nodes when the store transplants a home. That is a walk of every kept module at every
  check, where R2 costs nothing per check.
- **Refused:** declaration-relative NodeIDs everywhere, or conversion at the doors.
- **Refused:** link-filled places in #454 (see the later task above).
- **Refused:** lines per file for debug spans, as Go's export data has them (gosrc noder/writer.go:394-407). R1 keeps
  per-file lines only for what the code shows.
- **Refused:** an interface digest without the facts digest. Stages before the bodies read private bodies (R3).
- **Refused:** the interface digest in the summary.
- **Refused:** the shown text in the store's inputs.
- **Refused:** a proof of the alias cut. Passing every reached module's summary is simpler.

## 4. The defect: the store reports an E3005 that a fresh check does not

**Corrected 2026-12-23: this section names a wrong cause.** The E3005 is right, and the whole compile misses it. The one defect is that `publishHeadsOf` (check/extensions.maxon) records no conformance for an interface without associated types, so another module takes the clause for one that failed. It is fixed apart from this design. D4 below shows no wrong answer in any program known: K + C holds the cut by an assertion.

Reproduced at 117d8a3:
- the counting compiler is dig/bin/maxon-ke, which prints each failed task's errors.

**Mechanism.**
- In a whole compile, user's aliases task fails with three E3167 errors and the consequence
  `E3011 Unknown type 'Tagged.Tags'`. Its declare stage then gives `E3011 Unknown type 'Rows'`.
- The reason: the conformance that gives `Tagged` the typealias `Tags`, `extension Tagged implements Marked`, is an
  `ExtConform` of lib's tables. Lib's declare stage makes it, after the aliases stage user waited on. `conformsSeen` reads
  it through `tablesOf` (ast/extensions.maxon:~205-240), so user cannot find `Tagged.Tags` at its aliases stage.
- With `Rows` unknown, root's call `user.hidden(lib.free())` is not judged.
- After a comment-only edit of user, the store compiles user and root and keeps lib. Lib's transplanted home holds every
  part of its tables, its declare-stage ExtConform included.
- So user's aliases stage now finds `Tagged.Tags`. The E3011 consequences vanish, `Rows` is a real type, and root's verify
  reports the genuine mismatch: E3005 at main.maxon:5:30, expected 'Rows', got 'Array with Secret'.
- An edit of main, or of lib, does not show it, since then lib is either kept with user, or compiled.

**There are two defects.**
- **D4 (store).** A compiled reader's stage sees a kept module's products past the stage it waited on. A whole compile
  cuts what a stage sees at the stages it waited on; the transplant (driver/store.maxon `putKeptHomes`) does not.
  - Fix, in C: the view of a kept module gives each reading stage the parts and segments of the stages that reader waits
    on, as the live view does (the `Inputs.of` cut, ast/types.maxon:~1877 for shapes, and its equivalent for table parts).
  - Not closed by R2, which is about positions.
- **D5 (stock, whole compile).** An extension typealias that a conformance gives is not found by another module's aliases
  stage, because the conformance is declared later. The test's own comment says the typealias is given to other modules.
  - With the cause removed (`Secret` exported), the compile stops with
    `E3011 ... fatal: a refusal was hidden (a compiler bug: no error it follows from was reported): Unknown type
    'Tagged.Tags'`.
  - Fix, in piece E: the aliases stage takes extension conformances from the extensions' headers, or the lookup of a
    conformance-given typealias waits for the declare stage of the module that declares the conformance.
  - The case's expected output then gains whatever the whole compile reports, E3005 included, if `keepEarliestErrors`
    does not drop it.
  - Probe first: the exported-`Secret` variant is the failing case.
- **A cached build does not meet D4, by reading.** A restored or loaded module runs its stages up to the constants in the
  compile itself, and a restore only appends later parts (docs/COMPILER.md "the checked state"). Probe: a cached build
  after the same comment edit; its diagnostics must equal an uncached build's.

## 5. Acceptance cases

**P (fail today unless said)**

- **A generic in two modules.** A generic of base is instantiated in mid and in top. A line and a statement are added to an
  uncopied body of base above it, in a build that writes debug info. Base alone is lowered. These all equal a clean build's
  on every lane target: the sidecar, `debug --symbolize`, the profiler's names, and the generic's panic text and
  `__line__`. Today 3 modules are lowered.
- **An inlined body whose module was edited and not lowered again.** Top inlines a leaf of base. A line is added in another
  file of base, and top's entry is linked. Top's rows name base's current lines.
- **One compile for an edited copied leaf** (`compilesIn` == 1). Today it runs two.
- **Rename, move, duplicate and delete of a declaration under anchors.** Each, done to a declaration above a leaf that top
  inlines, gives the clean build's sidecar.
  - Rename and delete change the summary.
  - A move between files, or within its file, changes no key, and the rows follow it.
  - A duplicate changes the ordinal of the later same-named declarations.
- **driver/cache.maxtest:1407** ("a comment above a generic function that top has an instance of"): still `remakesTop:
  true` under P, because the generic's panic line moved.
- **The measured rows** (section 6), by the measure script.

**K + C**

- **K9 first.** Run the generator and the writers over maxon-bin, tests/modules and driver/store.maxtest. Any panic is a
  field the list missed, fixed in this landing.
- **K5.** Program an-added-method-calls-another-that-writes-a-region-bound, with a private body of `seqs` edited, restores
  `ext` and equals a clean build.
- **K8.** A store sequence where a kept module names a recompiled one whose inputs are unchanged. No panic, and the result
  equals a fresh check.
- **The store.**
  - driver/store.maxtest:233, :251 and :256 expect [low]. Today they get "",low,mid,top.
  - :247-250 keep low,mid,top (a fact, or a declaration).
  - :284-383 and storenames are re-derived by R3.
  - Every step is still held to a fresh check. This is a correction: it pinned the cost #405 accepted until #454.
- **A module with errors keeps the old rule.** A step that leaves the edited module with a type error re-checks its
  reachers.
- **D4.** The comment-only edit of user in tests/modules/a-surface-names-an-extension-typealias-of-a-hidden-interface-over-a-hidden-type
  reports exactly the fresh check's diagnostics (fails today: an extra E3005).
- **D5.** The exported-`Secret` variant compiles without the internal error (fails today).
- **Restore after a private edit (the build's new key).**
  - low, mid, top: a private body of low that adds nodes and asks for a new instance is edited, and a build runs; then top
    is edited, and a build runs.
  - Top alone is lowered, mid is restored, and outputs equal a clean build, with `--verify-cache`.
  - Today it lowers 2.
- **The audit's reproductions hold under the new key.** These are adv/p2 and p3 (lower-stage callee), stale.log
  (shapeIndex), y1-parts (shape parts), x1-fix (fix edits) and x3-stub (stub defaults).
- **Mutation gates, each of which must fail a case above:** drop K7's check; copy `defaultExpr` in a stub; skip the
  transitive adoption; keep a kept home's whole view (D4); leave `namesTables` out of the facts.
- **Fuzz (`fuzz --modules --native`, about 200 seeds).** New edits: `shiftedLines`, `addedNodes`, `changedString`,
  `addedComment` and `addedInstance`. Each seed makes a second sequential edit, and every warm build runs `--verify-cache`.

## 6. Targets

Base 117d8a3, default options, modules re-checked.

| row | today | P | K + C (after P) | full (P + K + C) |
|---|---|---|---|---|
| table a, d (a line added in a private body) | 29 | 1 * | 29 | 1 * |
| table b, c2 (nodes or length, no line) | 29 | 1 | 29 | 1 |
| table e, ast c, ast e (a copied leaf changed) | done twice | one compile | twice | one compile |
| ast a, b, c2, d (copied body) | 26 | 26 | 26 | 26 |
| g, f, h1: driver a | 2 | 1 * | 2 | 1 * |
| h2: table a, then driver a | 2 | 28 | 2 | 1 |
| h3, h4: table c or ast c3, then driver a | 28, 25 | 28, 25 | 1 | 1 |
| store: every measured edit | 26-29 | 26-29 | 1 | 1 |
| store: a fact changed, or errors | 1 compile | same | 2 compiles | 2 compiles |

\* Where no code that other modules copy and that can panic lies below the edit in the same file, as the measured
`--no-debug-info` figures show for these edits. Otherwise the row is the namers' count, as today with `--no-debug-info`.

The clean build must stay within paired timings of the base: C2 9959 ms, cached 4939 ms, peak 1445.1 MB, growth g 2.022.

## 7. Recommendation

Land P first, then K + C.

- **P** gives the build rows at a third of the risk of rev 2, with no code-generation change.
- **K + C** gives the server, h3 and h4, and undoes P's h2 regression. Its build key needs P's relative spans.
- **Link-filled places** are a later task, opened only if P's cases show that copied panics below common edits cost
  namers.
- **Which gain users feel most.** Agents build and test after every edit, so the build gain (13-16 s to about
  3 s) is felt on every task. The server's (5.6-9.9 s to diagnostics, down to about a module's check) is felt by editor
  users on each keystroke burst.

## 8. Wiki text

**Design-BuildCache:**
- R1, R2 and R3;
- the checked key is the unit key, plus the kept places, plus the reach over the interface digest and the summary;
- speculation skips edited copied functions.

**Design-language-server rev 5:**
- freshness is the reach over the interface digest and facts, plus the order part;
- two compiles on a change;
- modules with errors re-check their reachers;
- a kept home is viewed by stage (D4);
- diagnostics naming another module key on its source.

**Design-debug-info-by-default, point 5:** the digested spans are anchored.

## 9. Unproven, with the cheapest probe for each

1. **P keeps the sidecar, `--symbolize` and the profiler byte-identical** for loaded units after an edit above their
   copied code. Probe: P's first case on x64 Linux, comparing sidecars.
2. **Copied panic code below common edits is rare** (the * rows). Probe: for each body of maxon-bin, count the leaves and
   placed extents with a panic or `__line__` below it in its file.
3. **The cost of transitive adoption (K4).** Probe: count the adoptions and their added parts over a store check of
   maxon-bin, and time it.
4. **K9's classification finds no field beyond the audit's.** Probe: K9's first step.
5. **The D4 fix gives the whole compile's view without a cost per check.** Probe: read `Inputs.of` and the table parts'
   cut, then time a store check of maxon-bin.
6. **A cached build does not meet D4.** Probe: the build after the comment edit, against an uncached build.
7. **The facts digest covers every pre-bodies product derived from a private body.** The probe's list may be incomplete.
   Probe: grep check/ and resolve/ for reads of `FuncDecl.body` or `bodyRef` outside the bodies stage, and assert one in a
   gate run.
8. **`namesTables` as a fact changes no key it should not.** Probe: one store sequence that toggles a table name in a
   private body.

