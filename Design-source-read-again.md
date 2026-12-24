# A source read again in one run is the one read first, or an error that names it

STATUS: APPROVED 2026-12-24
REV:    1
BASE:   ff09453f, tree clean, 2026-12-24

Issues: maxon-lang/maxon#971 (part A), maxon-lang/maxon#956 (part B). One landing each, A first.

## 1. The problem

**A.** Fill the build cache, start `maxon build` with debug info, and save or remove a file of `runtime/` before the link. Actual: an
internal compiler error ("changed after its unit was made"). Expected: an error that names the file, exit 1.

**B.** A cached build computes SHA-256 over much of what it restores (#956).

## 2a. Source facts

**A**

- The two panics are in `ShellSources.read` (`backend/sidecar.maxon:218`, `:224`), reached by `sidecarBytes`, `compileProgram` and
  `linkUnits` (`driver/tasks.maxon:2213`). `linkUnits` has the list of errors; the functions below it have none.
- Only the runtime is read again there: its unit came from the cache (`loadedRuntime`, `driver/compile.maxon:936`) or it was shared
  (`ast.dropBody`, `compile.maxon:426`). A program's module keeps the text of its parse, so a save of it cannot reach the panic.
  This is narrower than the issue says.
- The shell holds the digest of the module, not of each file, so the comparison cannot name the file.
- `rename` (`driver/rename.maxon:1224`), `qualify` (`qualify.maxon:250`), `rewrite --owners` and services (`rewrite.maxon:511`, `:845`) and
  the minting of spec cases (`spec.maxon:1339`) read a file again, apply the offsets of the first read to it without a check, and
  write it. By reading: a save during the run gives a damaged source. `fix` and `fmt` write a text made from the first read over what was
  saved since.
- `driver/spec.maxon:2154` (`readText`) panics on any file that cannot be read; the commands above call it for sources.

**B**, a rebuild of `maxon-bin` after an edit of one private body, with 37 modules restored and 51 loaded; 551 MB digested in all:

| digested | MB |
|---|---|
| entries of units, whole, as they are read | 209.4 |
| outputs, for the build's record | 100.2 |
| records put in the cache | 72.2 |
| checked states, as they are read | 42.7 |
| build ids | 41.4 |
| sources and other files | 34.3 |
| bases | 31.0 |

- The 12.5 G of the issue's comment is the digest of every record. By callgrind, where SHA-256 runs in software, 2.16 G of 12.76 G is of the
  checked states; the rest is of the units' entries. The basis digest is 2.02 G.
- 82% of a checked state is its code. In this rebuild the code of 29 of the 37 modules, 11.4 MB, was read by nothing.
- When the cache's files are more than an hour old, `findChecked` (`driver/cache.maxon:2498`) reads and digests each state, drops it,
  and `restoreChecked` reads and digests it again: 37 of 37 states, 42.7 MB more.
- `bodies` is 908 to 965 ms of task time in a rebuild of 9.3 s. Native instruction counts were not available on the host.

## 2b. Test facts

No test pins either panic, and none changes a source during a command-line build. E1904 is pinned for a source missing at its first read.
`driver/cache.maxtest` prepares a shared runtime, edits it and compiles, as separate calls (`editRuntime`, `buildCacheEdit`): the point
between the two reads is held by the test itself.

## 3. The approach

**A.** `project` owns the decision, beside `SourceFiles`: a file read again is asked for with what the first read of it left (its digest, or its text),
and the answer is a closed union: the same text, changed, or gone. A new diagnostic, E1913, says that the file changed, or was removed, while the
command ran, and to run it again. Every second read goes through it:

- **The link.** A shell keeps the digest of each file beside the module's. `ShellSources` is made before anything is written, and gives its
  refusals to `linkUnits`, which adds them to its errors and links nothing, so the last executable stays.
- **Commands that write a source** (`rename`, `qualify`, `rewrite`, spec minting, `fix`, `fmt`): the file is compared with the text its
  edits were made from just before the write. A changed file is E1913 and is not written. All files of a command are compared before its first write.
- **A source gone at a first read** in these commands is E1904, not the panic of `readText`.

Between the comparison and the write a save can still be lost; no portable call closes that window, and it is no longer the length of a compile.
The coverage listing, the debugger's source window and a profile read a source in a later process: they hold no first read and are left as they are.

Rejected:

- **No second read, by keeping the runtime's line tables in the cache:** every cached build would load them, and it leaves the other commands as they are.
- **Using the new text in silence:** debug info would place code on wrong lines.
- **A `throws` through the backend:** the link already gives its refusals as data (`LinkFacts.refused`).

**B.** Recommended: **B1 alone**.

- **B1.** The state that `findChecked` read to copy it forward is given to `restoreChecked`, which digests it no second time. It protects as now: the
  digest is still taken over the bytes that are then parsed. Saves 42.7 MB in the first rebuild after an hour's pause, and nothing in a fresh one.
- **B2, not recommended.** Compare the tree of the basis with the parse in place of digesting it ([Design-basis-digest](Design-basis-digest)). The basis is
  31 of 551 MB here, and that page's measurement found it not worth its cost.
- **B3, not recommended.** Store a state's code as a record of its own, read only when a dependent inlines from it. Saves 11.4 of 551 MB.

What each digest protects: the basis digest, a checked key that left an input out; a record's digest, damaged bytes. Neither stands for the other,
and no digest that the build holds covers either. B1 needs no replacement for them. **B1 does not meet the acceptance of #956** (`bodies` back to its
time with the earlier hasher), and neither would B2 and B3 together by these figures. The large share is the units' entries, 209 MB, which is a survey and a design of its own.

## 4. Blast radius

**A:** `project/project.maxon`, `ast/decls.maxon`, `backend/sidecar.maxon`, `backend/backend.maxon`, `driver/` (`compile`, `tasks`, `rename`, `qualify`,
`rewrite`, `fix`, `fmt`, `spec`), `diag/codes.tsv`, `diag/messages.tsv`. **B1:** `driver/cache.maxon`, `driver/segstore.maxon`, `driver/tasks.maxon`.

## 5. Obligations

E1913 with its description; `gate generate`; the site's error pages; `docs/COMPILER.md` where it states the second read. No arm of a target, no change of
`runtime/`, no release note: no program is refused.

## 6. Acceptance

**A**

- `driver/cache.maxtest`: a runtime file edited, and one removed, between the runtime's preparation and the program's link, with debug info: E1913
  naming the file, and the executable of the build before still there. Red: both panic.
- One case for each command that writes: the file changes between the command's compile and its write; E1913, and the file is as it was saved.
  Red: the edits land at old offsets, or the save is overwritten.
- `project/project.maxtest`: same, changed and gone of the owner.

**B1**

- `driver/cache.maxtest`: with the store's files aged past the hour, a rebuild digests each state once. Red: twice.
- The existing cases of the store and of an edit of each kind stay as they are, and pass. `bodies` measured once before and after, with aged files.

## 7. Staging

Two landings by the task's own terms: A, then B1.

## 8. Open questions

1. Is A approved, with the commands that write a source in it?
2. Is B1 the whole of #956, or is more wanted: B2, B3, or a survey of the units' entries as a task of its own?

## 9. Amendments


**Amendment 2026-12-24:** part B is B1 alone, and #956 closes with it. The digest of the units' entries has an issue of its own.
