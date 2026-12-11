# Debug info on by default, `--no-debug-info` the only flag, the build cache kept, the sidecar's globals and constant words filled (#410)

STATUS: LANDED 08189c7a
REV:    1
BASE:   78f0da4a, tree clean, 2026-12-11

## 1. The problem

`maxon build app.maxon` writes no `app.mxdbg` today: debug info is opt-in (`--debug-info`). The goal is that `build`, `run`
and `test` write it unless `--no-debug-info` is given, and that a build that writes it still hits the build cache.

Expected after the change, for any project:

- `maxon build app.maxon` writes `app` and `app.mxdbg`; `maxon build --no-debug-info app.maxon` writes `app` alone, the
  same bytes.
- A second `maxon build app.maxon` with nothing changed compiles no module: every unit, the runtime's included, comes
  from the cache, and its `app.mxdbg` is byte-for-byte the sidecar of the cold build.
- `maxon debug --dump-info app globals` lists the runtime's debugger-readable words with their image offsets, and
  `consts` lists the constant words of folded locals; today both sections are written with no record.
- `--debug-info` is refused like any unknown flag.

Measured on the base (x64 Linux VM, 4 cores, building `maxon-bin/` as `gate selftime` does, best of nine in three
interleaved rounds):

| build | best ms | median ms | peak RSS |
|---|---|---|---|
| cold, plain | 4178 | 4253 | 932 MB |
| cold, `--debug-info` | 4927 | 5114 | 1172 MB |
| warm, plain | 694 | 765 | 342 MB |
| warm, `--debug-info` | 4926 | 5058 | 1201 MB |

The executable is 11,976,104 bytes either way, the same bytes; the sidecar is 31,306,494 bytes. A warm debug build is
a cold one: the cache is bypassed.

## 2a. Source facts

- Flags: `--debug-info` / `--no-debug-info` at `commandline/flags.maxon:44-48`, help at `commandline.maxon:193-194`, `:224`;
  parsed at `driver/driver.maxon:225-228`; `Options.new` sets `debugInfo: false` (`driver.maxon:135`). The project
  field `debug_info` defaults to true (`projectfile/projectfile.maxon:296`) and is ANDed in at `driver.maxon:409-414`.
- Every internal build defaults to no debug info: the spec runner sets it per test (`driver/spec.maxon:2233`), the run
  task runner (`driver.maxon:381-388`), `test` (`testrun.maxon:1002`).
- The cache's unit is one `backend.CodeUnit` per module (`driver/tasks.maxon:1074-1101`), serialized by hand in
  `backend/unitfile.maxon:6-118`, which drops `lineOffsets`, `lineSpans`, `lineOrigins`, `siteCallees`, `siteCalls`,
  `debugFrames`, `debugLocals` (`backend/unit.maxon:506-518`). `usesBuildCache` refuses any `debugInfo` build
  (`driver/cache.maxon:196-204`). The key (`CompileKeyInputs`, `cache.maxon:216-232`, digested by `cache_gen.maxon` from
  `cache.tsv:41`) has no `debugInfo` or `keepsSpans`, though the checked-state IR carries spans
  (`ir/cache_gen.maxon:646`). `entryFormat = 3` (`cache.maxon:40`).
- With `debugInfo` the runtime is compiled whole and never from the cache (`driver/compile.maxon:561`, `:606`); a
  runtime loaded from the cache has no text, so `SourcePlace` finds no file (`backend/sidecar.maxon:94-97`).
- `keepsSpans` changes no code byte: it only records (IR span column, `f.debug`, carry-only blocks in the opt and backend
  passes, `noteSpan` in the encoders, `LocalHarvest`, `describesLines`).
- Handles in the debug facts: `DebugLocal.ty` is an `ast.TypeID` (`backend/locals.maxon:19-27`); a nominal TypeID encodes
  the module's index and allocation order (`ast/types.maxon:1196-1235`), a structural one hashes those
  (`ast/shapes.maxon:1-6`). `SpanOrigin.module` is a `diag.ModuleID`, the module's index (`ir/spans.maxon:24-31`). A
  unit is keyed by module path, so one cached unit serves programs where that module has another index; the unit file
  holds no handle today (`unitfile.maxon:1-3`). A cached module runs only up to its constants stage
  (`tasks.maxon:199-218`), so types made in bodies (generic instances used only in bodies) are not in its table.
- `DebugTypes.close(p, ms, ty)` (`backend/debugtypes.maxon:98-365`) reads names, kinds, fields, cases and layouts from the
  type table and turns each into plain data (names, sizes, aligns, flags, element and field references,
  `debugtypes.maxon:72-90`). `writeSidecar` (`backend/sidecar.maxon:13-66`) closes the types at write time.
- Spans are a 32-bit offset into the module's text plus a unit-local origin index; only `lineOrigins[].module` is a
  handle (`ir/spans.maxon:1-31`, `unit.maxon:539-546`). **Key gap:** an inlined callee's spans are offsets into its
  module's text, but the dependency summary digests the leaves by `ir.irText`, which prints no span
  (`cache.maxon:447-484`, `ir/function.maxon:645`): an edit that only moves a dependency's leaf would keep stale rows in a
  cached unit.
- The mxdbg format declares the globals (16-byte records) and constant-words (4-byte) tables with no record layout
  (`mxdbg/format.maxon:9`, `:83-91`, `:129-131`); the writer writes both with count 0 (`mxdbg/writer.maxon:195-197`,
  `:221-222`); the reader maps neither (`mxdbg/reader.maxon:52`); `debug --dump-info` has no section for them
  (`driver/debug.maxon:350`, `:371-381`).
- The old compiler (`3837104a`): a global record is nameOff@0, nameLen@4, imageOffset@8, slotBytes@12; a constant word is
  one signed word. Globals were `debuggerReadableGlobals(target)` (`DebugContract.maxon:38-55`), written by
  `writeGlobalsTable` with the data RVA of each slot. Constant words held the words of folded aggregate locals
  (`foldedAggregatePlacement`, `MxdbgEmit.maxon:829-861`, kind `FoldedAggregate`, locValue the first index); a folded
  scalar was kind `Constant` with its value inline (`:863-868`).
- The new runtime's image words are `runtimeGlobals` (`backend/entry.maxon:90-101`: `g.heap`, `g.stdout`, `g.stderr`,
  `g.tlsSlot`, `g.tlsOffset`, `g.mainContext`, `g.processStart`) and `emitStartData` (`backend/start.maxon:73-103`:
  `g.cpuFeatures`, `g.exitCode`, `g.exitSet`, `g.pinDepth`, `g.boundsTests`), named in `ir/runtime_entries.tsv`. The
  scheduler (procs, all threads, preempt-off, debug-stream base, main green) is reached through `g.mainContext` at the
  offsets of `runtime/layout_gen.maxon`. There is no all-greens list, hold epoch, program-started or saved-frame word.
  A data symbol's image offset is `pieceRva` (`backend/linker.maxon:571-580`, `:724-730`), in hand where
  `describeLines` runs (`linker.maxon:449`).
- Constant locals: a binding's `debugValue` names its IR register (`ir/bindings.maxon:21-81`); `locals.maxon` receives the
  IR function, so it can see a register defined by `opConst` (`ir.constValue`) or a constant aggregate's `Datum`
  without touching `isel.maxon`. Today such a local is optimized out (`locals.maxon:827-830`). The debugger reads
  Register and StackSlot only (`debugger/values.maxon:101-164`): a Constant record would show as read-failed.

## 2b. Test-surface facts

- `tools/gate/suites/debuginfo.maxon` (gate step "debug info", part `main`): `sameExecutable` (`:932-943`) builds plain
  and with `--debug-info` and requires the same bytes and a sidecar; `debugBuilt` (`:1064-1072`) and the
  dump pins (`localsExpected` `:250-258`, `holdingsExpected` `:322-341`) build with `--debug-info`; all its builds are
  uncached (`buildOne` `:922-930`). Sessions are Windows-only (`:505-513`).
- `tools/gate/cachetest/cachetest.maxon` (gate step "cache"): cached executables equal uncached ones (`:451`); a hit is
  shown by `--timings` lacking `compile timings, goal units` (`runtimeNotCompiled`, `:161-171`). It compares no sidecar.
- `driver/cache.maxtest:102-138`: key-distinctness cases. No `mxdbg/*.maxtest` exists; `backend/sidecar.maxtest` has one
  test (root path).
- MCP: `mcp/debug.maxon:168` passes `--debug-info`; `tests/servers/mcp/DebugSession.maxon:41`, `:144`; `debug-builds-are-swept`
  counts sidecars; `inline-source-is-staged-outside-the-project-and-removed` (`:18`, `:31`) and
  `dump-ir-answers-the-ir-text` (`:11`, `:15`) count files in the scratch, which a default sidecar changes.
- `tools/gate/bindir/bindir.maxon:38-61` sweeps unowned entries of `bin/`: a sidecar beside every gate program would be
  swept and printed each run.
- Packaging already deletes `*.mxdbg` (`tools/scripts/release.sh:101-108`, `freeze-seed.sh:94`,
  `.github/workflows/release.yml:190`); `.github/workflows/install-script.yml:732` runs the installed release with
  `--debug-info`.
- `specs/debug-info-spans.md:11-16` already calls debug info the default and cites a byte-identity test
  (`tests/debug/byte-identical-debug-info.maxtest`) that does not exist.

## 3. The approach

**Flag.** `--debug-info` is deleted. `Options.new` takes debug info from the project field `debug_info` (default true),
and `--no-debug-info` turns it off. Commands that build for themselves (spec runner, corpus, the run-task runner,
`test`'s helper builds that write no program for the user) keep stating it explicitly.

**The cache carries the debug facts.** `keepsSpans` joins `CompileKeyInputs`: a recording build and a non-recording one
keep separate entries, because the IR and units differ (the restored IR already carries spans). A recording build uses
the cache exactly as a `--no-debug-info` build does, the runtime included (`compile.maxon` stops compiling it whole
under debug info; a cached runtime unit carries its rows like any other). The unit file gains the debug facts, holding
no handle:

- rows, inline sites, callees and calls as they are (offsets and link names);
- each origin's module by its path, mapped back to the current index on load;
- **each unit's own closed debug types**: `DebugTypes` closes the types a unit's locals and frames name at emit, while
  the module's type table is whole, into a unit-local table of plain records; `DebugLocal.ty` becomes an index into it;
  the sidecar writer merges the units' tables into one, deduplicated by structure (cycle-safe), so the types section
  of a warm build equals the cold build's.
- `entryFormat` rises; `holdToEntry` (`--verify-cache`) compares the new fields.

The key gap is closed with it: when spans are kept, the dependency summary digests an inlined leaf's spans too.

**Globals.** The roster of debugger-readable runtime words is one table: a column of `ir/runtime_entries.tsv` (the
source of the runtime's data symbol names), generated, so the writer, the reader's dump and the docs read one list.
The linker resolves each word's image offset with `pieceRva` beside `describeLines` and the sidecar writes a record per
word (name, image offset, slot bytes). The roster is the new runtime's equivalents of the old list: `g.mainContext`
(the door to the scheduler's procs, threads, preempt-off and debug-stream words, whose offsets the layout section
can carry), `g.tlsSlot`/`g.tlsOffset` (the TEB-offset word, where the target has it), `g.processStart`,
`g.pinDepth`, `g.exitCode`, `g.exitSet`. Words the old runtime had and this one does not (all-greens list, hold epoch,
saved frame) have no record.

**Constant words.** `locals.maxon` records a binding whose value register is an `opConst` as kind `Constant` (value
inline when it fits the record's figure, else in the constant-words table) and one whose value is a constant
aggregate's datum as `FoldedAggregate`, its words in the constant-words table, as the old compiler did. The debugger's
value reader learns both kinds (a defect today: it would show them as read-failed). Unit-local constant words travel
in the unit with the locals.

**Pins.** `debug --dump-info` gains `globals` and `consts` sections; the reader gains their accessors; the debuginfo
suite pins both; a new `mxdbg` module test round-trips both tables through writer and reader.

**Alternatives rejected:**
- Always record (no `keepsSpans` in the key, `--no-debug-info` only skips the file): every `--no-debug-info` build pays
  the recording's time and memory for nothing.
- Debug info in the key but units without debug facts (re-compile on a debug build): the ruling's "a default build hits
  the cache".
- Stable keys for types re-resolved on load: a cached module's table lacks body-made instances, and there is no
  name-to-TypeID index.
- Raw handles under a basis digest (as the checked state): units are reused across programs where a module's index
  differs.
- Globals from a hard-coded list in `sidecar.maxon`: a second roster beside `runtime_entries.tsv`.

## 4. Blast radius

Implementer A (opus) — the cache carries the debug facts:
`backend/unitfile.maxon`, `backend/unit.maxon`, `backend/debugtypes.maxon`, `backend/locals.maxon` (the type index only),
`backend/sidecar.maxon`, `backend/lines.maxon`, `driver/cache.maxon`, `driver/cache.tsv` (+ `cache_gen.maxon` regenerated),
`driver/cache.maxtest`, `driver/compile.maxon`, `driver/tasks.maxon`, `tools/gate/cachetest/`.

Implementer B (sonnet) — the flag and every caller, run in parallel with A:
`commandline/`, `driver/driver.maxon`, `driver/debug.maxon` (refusal texts only), `mcp/`, `tests/servers/`,
`tools/gate/suites/debuginfo.maxon` (flag uses, `sameExecutable` with `--no-debug-info`), `tools/gate/bindir/`, the gate's
program builds, `.github/workflows/install-script.yml`, `docs/CLI_REFERENCE.md`, `docs/COMPILER.md` "Debug info" and
"Build cache", `docs/DIFFERENCES.md`, `docs/QUICK_REFERENCE.md`, `docs/internals/debugger.md` (rewritten for
`mxdbg/`, `backend/sidecar.maxon`, `debugger/`), the debugging page, `plans/debug-host.md` and `plans/debug-rows.md`
deleted, `plans/README.md`, the site regenerated.

Implementer C (opus), after A — globals and constant words:
`mxdbg/format.maxon`, `mxdbg/writer.maxon`, `mxdbg/reader.maxon`, a new `mxdbg/*.maxtest`, `ir/runtime_entries.tsv` (+
generated), `backend/linker.maxon` (`describeLines` callers), `backend/lines.maxon`, `backend/sidecar.maxon`,
`backend/locals.maxon`, `debugger/values.maxon`, `driver/debug.maxon` (dump sections), the dump pins of
`tools/gate/suites/debuginfo.maxon`, the docs' section lists.

Untouched: `runtime/**`, `backend/isel.maxon`, `strings.maxon`, `routines.maxon`, `codegen.maxtest`.

## 5. Obligations

- Generated: `cache_gen.maxon` from `cache.tsv`, the runtime entries' generated files from `runtime_entries.tsv`
  (`gate generate`).
- No new diagnostic: `--debug-info` fails as any unknown flag.
- No `runtime/` change, so no seed.
- Docs: `docs/CLI_REFERENCE.md`, `docs/COMPILER.md` ("Debug info", "Build cache"), `docs/DIFFERENCES.md` (`test` writes a
  sidecar; the two tables are filled), `docs/QUICK_REFERENCE.md`, `docs/internals/debugger.md`, the debugging page
  (keeps its "returns in a later release" caution), then `node website/scripts/sync-docs.mjs`. A command change: no
  `RELEASE_NOTES.md` entry.
- The duplication ledger: `MxdbgWriter.build` groups (`tools/dupes/maxon-bin.txt`).

## 6. Acceptance

- `tools/gate/cachetest`: a default (sidecar-writing) warm build of the cache's project compiles no goal unit and no
  runtime, and its sidecar equals the cold build's byte for byte. **Red today:** debug builds bypass the cache.
- `tools/gate/cachetest`: after an edit that moves only an inlined leaf of a dependency, the warm build's sidecar equals
  a cold build's. **Red today** once the cache is on (stale rows); it holds the key's span digest.
- `tools/gate/suites/debuginfo.maxon` `sameExecutable`: default and `--no-debug-info` builds are the same bytes, the
  default writes a sidecar and `--no-debug-info` none. **Red today:** the default writes none.
- `driver/cache.maxtest`: keys differ when only `keepsSpans` differs. **Red today:** it is in no key.
- `mxdbg` module test: a globals record and constant words round-trip writer → reader. **Red today:** no accessor.
- debuginfo suite: `--dump-info <exe> globals` lists `g.mainContext` with a nonzero image offset; `consts` and the locals
  of a program with a folded aggregate local show `FoldedAggregate` and its words. **Red today:** no section.
- `commandline.maxtest`: `--debug-info` is an unknown flag. **Red today:** it is accepted.

## 7. Staging

ONE landing.

## 8. Open questions

1. `keepsSpans` in the key (separate entries for recording and non-recording builds) rather than always recording.
2. Per-unit closed debug types merged at the sidecar, rather than stable keys.
3. The globals roster: the words named above, as a column of `runtime_entries.tsv`.
4. Constant words: `Constant` and `FoldedAggregate` recorded by `locals.maxon` from the IR, plus the debugger reading
   them.
5. Whether the release archives should ship a sidecar: left as they are (they delete it); the question is named in the
   report.

## 9. Amendments

2026-12-11, at approval (the rulings on §8):

1. `keepsSpans` joins `CompileKeyInputs`, filled in `CompileKeyInputs.of` from `options.debugInfo`. Always recording is
   refused: a `--no-debug-info` build would pay the recording for nothing.
2. Per-unit closed types, merged by each type's **link name** (the identity `leafDigest` uses), not by structure. Two
   records under one name that differ are a compiler defect, and the writer panics. A cold build takes the same per-unit
   path, with no whole-table close at write. Implementer A first confirms that link names are unique per program for
   every type a local can have, closures included.
3. The roster: `g.mainContext`, `g.tlsSlot`, `g.tlsOffset`, `g.processStart`, `g.pinDepth`, `g.exitCode`, `g.exitSet`.
   - It is a new row kind `readable<TAB>entry<TAB>why` in `ir/runtime_entries.tsv`, which `tools/gen/builtin` refuses
     unless it names a role-`global` entry. A column on every row is refused.
   - Which words a target has comes from `runtimeGlobals`/`emitStartData`. A word the target does not define gets no
     record by that table, never by a missing-symbol skip.
   - Layout figures for the scheduler stay out (a later task: green-thread listing).
4. Constant words are in scope.
   - `debugger/values.maxon` `recordWord` becomes a `match` over every `MxdbgLocKind`.
   - A binding is recorded only where its one value register holds across its scope.
   - A FoldedAggregate is recorded only when every word is a plain value; an address word keeps the local
     OptimizedOut, decided by one named predicate.
   - The words are unit-local and are rebased by the writer.
5. With `keepsSpans`, the leaf digest covers everything an importer copies that `irText` does not print: the spans,
   each origin by module path, and the `f.debug` entries. It is one function beside `leafDigest`.
6. One landing.
   - Order: B (the flag), then A (the cache), then C (the sections). They run in sequence because they share one
     checkout and one compiler build, and A's acceptance needs B's default.
   - A cached runtime is a shell with no text. The sidecar writer reads the runtime's files by the shell's names after
     checking `sourceDigest`, and a mismatch panics.

Acceptance added:

- cachetest, a mixed build (one module recompiled, the rest cached, a generic instance made only in a body): the
  sidecar equals the cold build's.
- cachetest: a default build passes under `--verify-cache`.
- `tools/gen/builtin` refuses a `readable` row that names a non-global entry.
- A `debugger/values` test, through a reader built by the writer, reads a Constant local and a FoldedAggregate local.
- Each new section's dump pin names its record fields.

The page could not be pushed to the wiki from this host (no credential for the wiki repository). It lives in the
landing's report instead.

2026-12-11, amended FACT (implementer A): type link names are not program-unique for debug records: a branded function type has its bare shape as link name (`ast/project.maxon:1380-1389`), and an interface has its bare name with no module or type arguments (`:1347`). The merge key becomes one function beside `typeLinkNameIn`, a debug type key: the link name, extended where it is not unique (a function type adds its brand and the captures mark; an interface adds its module path and type arguments), plus the in-place bit. Symbols are unchanged. The panic on a differing duplicate under that key stays.

