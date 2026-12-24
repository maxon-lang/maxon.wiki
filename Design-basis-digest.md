# The basis digest of a checked state digests, of the tree, only what a stage after the parse changed

STATUS: NOT BUILT 2026-12-24, but for section 4 (d91d76c8). A prototype took away 16% of the SHA-256 in the stage, where half was asked: most of it is the digest of each state as it is read.
REV:    1
BASE:   02e8e804, tree clean, 2026-12-24

Issue: maxon-lang/maxon#956.

## 1. The problem

Every module that a cached build restores or keeps has its whole basis (`ast.ModuleBasis`) stored to bytes and digested by
SHA-256 (`basisDigest`). The digest is in no key: it checks that the checked key left no input out (#558), and a state made on
another basis stops the compile. Most of what it digests is the module's own parse, which the checked key holds already.

Bytes of the 90 bases that one build of `maxon-bin` with an empty cache digests, 100.6 MB in all:

| field | MB |
|---|---|
| tree | 60.3 |
| funcLists | 19.6 |
| typeLists | 12.5 |
| shells | 5.0 |
| tables | 3.2 |
| instances | 0.0 |

## 2. What covers each table

The checked key (`checkedNameOf`) holds the module's source digest (its files' names and contents, its path and the defines it
claims), the compile's key inputs (compiler, target, debug stream, spans, source order, tier) and the index of the module.

| part of the basis | held digest that covers it | what moves that digest | the planted change that shows it |
|---|---|---|---|
| tree: records, list words, strings and groups that are as the parse left them | the source digest and the compile's inputs, in the checked key | any edit of the source, a define, the target, the tier, the module's index | an edit makes a new checked key, and no state is found; two bases of different parses with nothing written since have one digest |
| tree: elements that a later stage changed or appended | none | | digested, by index and value: a record rewritten, a node appended, a list word, a string, each `otherBasis` |
| tree: `module`, `conditionalOtherwise` | none | | digested whole |
| typeLists, shells | none: which shapes a module composes itself is not proven to follow from the outlines | | digested, as now |
| funcLists, instances | none: `diverges` and the flags of parameters follow from private bodies of dependencies, which no outline holds | | digested, as now |
| tables | none: the tier decided some of it (#558) | | digested, as now |
| tree: text, lines, name uses and the other `derived` fields | not in the basis, as now | | |

`minted`, an input of the parse that no key holds, is to be shown to move diagnostics only, or joins the key.

## 3. The approach

A compile keeps a share of the tree that the module's resolve starts from until the basis is taken. `ModuleBasis` gets it as
`parsed`, and a row `since ast.ModuleBasis.tree parsed` of `cache.tsv` has the generator write the comparison from the declaration
of `ast.Tree`: of each array its count and the index and value of each element that differs from the parse's or lies past its count, and
every other field whole. A field added to the tree is in it, or generation fails. The parse's tree is frozen, so a later
write goes to a copy. The judging of places stays over all that is digested; for the parse's records it judges nothing, as a
tree's places are its own. A module compiled anew takes the same digest. `--verify-cache` does not change. `checkedFormat` moves, so a
state of the earlier format is a miss.

Rejected:

- **No basis digest at all:** a key that leaves an input out would restore a stale state in silence.
- **The held digests stored in the state and compared:** the key is made of them, so the comparison never fails.
- **Marking each site that writes a tree:** the tree has no single writer, so a new site would go undigested in silence.
- **A weak hash to find the changed parts:** #78, ruling 3.

## 4. A defect in the same check

By reading (a reproduction is being written): a compile that speculates a dependency's summary keeps the checked key of a module
above it, though an edit of a private body made a function of the dependency diverge, which the declarations of the module
above read. Its restore then stops the compile as a fault of the key, before the misprediction has the compile done again. In a
compile that speculates, another basis is to be a misprediction: the module is compiled whole and the compile is done
again without speculation, where a fault of the key still stops it.

## 5. Blast radius

`tools/gen/cache/` and its tests, `driver/cache.tsv`, the generated `ast/cache_gen.maxon`, `ast/state.maxon`, `driver/tasks.maxon`
(`ModuleWork`, `parseTask`, `takeParse`, `moduleTask`), `driver/cache.maxon` (`restoreChecked`, the plan, `checkedFormat`), perhaps
`driver/latertarget.maxon`, `docs/COMPILER.md`.

## 6. Acceptance

- `ast/state.maxtest`: bases of different parses with nothing written since have one digest (red: the whole tree is digested); a record,
  an appended node, a list word and a string that a later stage changed each give `otherBasis` (the comparison is new).
- `tools/gen/cache/cache.maxtest`: what a `since` row writes, and the two rows that it refuses (red: no such row).
- `driver/privateedits.maxtest`: the defect of section 4.
- The tests of the store, and 200 seeds of `fuzz --modules --native`, once on the final code.
- `bodies` of a cached rebuild at most 1.10 times that of the same compiler with the earlier hasher, on one host; peak memory at most
  5% up.

## 7. Staging

ONE landing.

## 8. Open questions

None but the approval.

## 9. Amendments

