# build keeps a build record, says Up to date, takes --rebuild, and locks one output
STATUS: APPROVED 2026-12-13 (the plan is maxon#419's comment "Ruling: the up-to-date build, first landing", R1–R6)
REV:    1
BASE:   b5ed9be1d0, tree clean, 2026-12-13

## 1. The problem

`maxon build main.maxon` run twice over an unchanged tree compiles twice and prints nothing both times. It should print
`Compiled -> <path>` on the first run and `Up to date -> <path>` on the second, without compiling. `--rebuild` compiles
anyway, and a second build of the same output waits for the first.

## 2a. Source facts

- The options are `type Options` (driver/driver.maxon:19-184). `buildsFor` (167) sets usesCache and debugInfo for each command. The flag loop is at 207-278, and `build` is dispatched at 327 (`buildCommand`, 356).
- Every build road ends in `buildPath` (compile.maxon:163) → `buildWith` (174) → `finishCompile` (executor.maxon:345-397). `finishCompile` calls `Process.exit` at 392 unless keepsRunning, answersErrors, runsTests or countAllocations is set.
- Builds of a project's runners, `test`'s executable and `checkPath` also reach `buildPath`. `run` reaches it through `builtAndRepeated` (driver.maxon:439-452).
- The output path is decided by `projectfile.pathOutput` (projectfile.maxon:1258) and `buildOf` (1219). The image is written in place (image.maxon:197-203), followed by `<out>.map` and the sidecar `<out>.mxdbg` (backend.maxon:55-67).
- The cache root is found by `cacheRoot` (cache.maxon:80-87). `MAXON_RUN_CACHE_ROOT=off` turns the cache off, and `usesBuildCache` (297) is false for the observing options.
- `CompileKeyInputs` is declared at cache.maxon:313-335. Its digest is generated from `cache.tsv` (`digest driver CompileKeyInputs UnitKeyInputs`, cache.tsv:45) into `driver/cache_gen.maxon` by tools/gen/cache.
- No table classifies the option fields. Some reach no key: productVersion, attachable, emitMap, honoursHashEnvironment, timings and the output path. defines reach a key only through the source digest (tasks.maxon:621-630).
- `rewriteWhole` (cache.maxon:1140-1147) writes a temporary file and renames it over the target. Its callers are `writeWhole`, `markUsed`, `refreshChecked` and `keepRecord` (releases.maxon:384), and it is the only rename in maxon-bin. `recordPlaceOf` (releases.maxon:197-213) keys a record by the physical identity of a path.
- The disk door is `project.Walk` with its `DiskView` (places.maxon:164; diskrecord.maxon:405). `DiskView.over(record)` records each file's stamp and content digest, and each directory listing. Nothing enumerates what was recorded yet.
  - Parse tasks run in parallel, each making its own non-recording walk (project.maxon:1570). The module's combined `sourceDigest` (1578) is computed from the bytes it read, but per-file digests are not kept.
  - The runtime shell is digested through `moduleSourceDigest` (1625).
  - Discovery is one walk (compile.maxon:117). It lists the program tree and the whole stdlib tree without parsing imports (`addLibraryAt`, project.maxon:244). `discoverRuntime` (1823) takes no walk.
- Compiler identity: `compilerIdentity()` (cache.maxon:219-228).
- `stdlib` `FileLock` (stdlib/system/filelock/FileLock.maxon) offers `acquire`, `tryAcquire` and `release(destructs self)`. The OS frees it when the process ends. tools/gate/sys/machinelock.maxon:31-45 is the try-then-wait model. The driver holds no lock today.
- There is no `--rebuild` flag. The word `rebuild` is the project-file key `rebuild_with_output` (projectfile.maxon:289).

## 2b. Test surface

- Command tests live in tests/servers/cli/, named `<command>-<what>.maxtest` and staged with `harness.freshOutsideCheckoutDir`. The harness provides `spawnCompiler` (waits), `spawnServer` (streams), `CacheRootVariable` and `backdatedToTheYear2000`.
- Cases that break when `build` prints:
  - The tests/modules `// build:` cases that compare stdout exactly (buildcase.maxon:105, test.maxon:1377). Seven are affected: two expect empty stdout and five expect `Compiled the build runner (app.maxproj)`.
  - The gate's cache test (tools/gate/cachetest/cachetest.maxon:226-229) compares whole outputs between differently named outputs, and rebuilds one output repeatedly.
- Cases a new file could break:
  - `build-over-a-cache-root-that-cannot-be-made-...` requires exactly one stderr line.
  - `soleVersionRecordUnder` requires exactly one `*.mxpv` under the root.
  - The MCP inline-source case counts what is left under TMP.
- Docs that describe this behaviour: docs/CLI_REFERENCE.md (build at 10-11, "Not in this compiler yet" at 948-954, the runner line at 694-700, the cache root at 585), docs/COMPILER.md "Build cache" (2107) and line 876, docs/DIFFERENCES.md:1897, and on the website cli/index.md, cli/later-releases.md:21 and cli/project-structure.md:332.

## 3. Approach

The ruling's R1–R6:

- **The key.** The key is `BuildKeyInputs`: `CompileKeyInputs` plus the link-level fields. Its digest comes from a `digest` row of cache.tsv. cache.tsv gains one `option` row per field of `Options`, giving its class (`key`, `link` or `none`) and, for key and link, the field of the key record it feeds. tools/gen/cache fails on an unclassified field, a row naming no field, or a key or link row whose target field does not exist.
- **The record.** It lives at `<root>/builds/<physical identity of the output>`, beside its lock. It holds:
  - the key digest and the compiler identity;
  - each file the build read, as path and content digest, carried out of the parse products, the runtime shell digest and the library scan, all from the bytes actually read;
  - each directory the discovery walk listed, recorded by a `DiskView.over` given to that walk and to `discoverRuntime`;
  - the digests of the output and its sidecar as written.
- **Writing.** The record is written by `rewriteWhole`, the one write-then-rename helper.
- **The lock.** `build`, and only `build`, takes the output's `FileLock`. It first tries; if the lock is held, it says once on stderr that it is waiting, then acquires. It holds the lock from the freshness decision until the record is written. Freshness is checked by content alone. A fresh output prints `Up to date -> <path>`. Otherwise the build compiles, and `finishCompile` writes the record and prints `Compiled -> <path>` before it exits.
- **When there is no record.** The cache off, an observing option (`usesBuildCache` false) or `--rebuild`'s compile keeps none. `--rebuild` writes a new record after compiling.
- **Rejected:**
  - Listing the whole stdlib with digests: it reads every library file on every check.
  - Modification times: refused by R2.
  - Digesting files again after the compile: an edit made during the compile would then read as up to date.

## 4. Blast radius

- driver/driver.maxon, compile.maxon, executor.maxon, cache.maxon, cache.tsv, cache_gen.maxon, and a new buildrecord.maxon
- project/ (per-file digests in the parse product; the walk to `discoverRuntime`; a reading accessor on `DiskRecord`)
- commandline/ (`--rebuild`)
- tools/gen/cache
- tools/gate/cachetest
- tests/modules (the seven cases)
- new tests/servers/cli/build-*.maxtest
- docs and the site sync

## 5. Obligations

- `gate generate` for cache_gen.
- docs/CLI_REFERENCE.md (`build`, `--rebuild`, the runner line, "Not in this compiler yet" keeping only what the second landing brings), docs/COMPILER.md "Build cache", the DIFFERENCES.md entry, and `cache clear` deleting records.
- No release-notes entry: the change is to a command's output.
- No runtime change and no new error code.

## 6. Acceptance (red today: `build` prints nothing and always compiles)

New tests in tests/servers/cli/:

- `build-twice-over-an-unchanged-tree-says-up-to-date`
- `build-after-an-edit-that-keeps-the-modification-time-compiles`
- `build-sees-a-file-added-to-the-program`
- `build-with-rebuild-compiles-an-up-to-date-output`
- `build-after-the-output-changed-compiles`
- `build-with-another-option-compiles`
- `build-with-the-cache-off-always-compiles-and-keeps-no-record`
- `build-of-an-output-another-build-holds-waits-and-says-so-once`: the test holds the output's lock itself with `FileLock`.

## 7. Staging

ONE landing.

## 8. Open questions

None: the ruling settles the approach.

## 9. Amendments
