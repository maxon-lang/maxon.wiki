# Class plans

Each plan below is for one class of defects that share a mechanism: the design that removes the class, and the
ordered stages that land it. The class issue on GitHub holds the same plan and the folded member issues; the
wiki page is what a session works from.

## Working a plan

The `work-plan` skill is the procedure (`/work-plan <plan>`, or `/work-plan <queue>` for that queue's next
plan). In short:

- **Two queues, A and B, one session each.** A session works only its own queue, in turn order, so no plan
  is claimed.
- **One session works one plan, stage by stage,** in the order its "Stage order" table gives. A stage is one
  local commit, and its box is ticked on the plan's page; no code is pushed between stages.
- **A stage starts only when everything it waits on is done:** a stage of this plan ticked, a stage of
  another plan landed with that plan (a tick there is not enough), an issue closed.
- **The plan lands once, after its last stage:** its stage commits are squashed into one commit that
  carries `Fixes #<class issue>`, and the plan's "Done" cell below is marked once it is on `main`. Comments and documentation are written then, on the plan's final shape.
- **An open question takes the plan's recommendation,** recorded under the plan's "Rulings".
- **`deferred`** marks a stage, or a whole plan, that is left out of the queues: it is skipped, and its class
  issue stays open for it.
- "Not beside" names stages that change the same files: whichever plan lands second rebases over the first.

## The plans

A plan whose "Done" cell says `closed` is a record, and is not worked.

| Plan | Class issue | Priority | Stages | Queue | Turn | Done |
|---|---|---|---|---|---|---|
| [ownership](Design-ownership): Every fact about a value rides one record: written where the value is minted, merged or carried round a loop, and read by every ownership and region rule | [#309](https://github.com/maxon-lang/maxon/issues/309) | P0 | 12 | A | 1 | closed |
| [declaration-identity](Design-declaration-identity): Every declaration has one resolved identity (origin, layer, owner, kind): no lookup, key or message rebuilds it from a spelling | [#18](https://github.com/maxon-lang/maxon/issues/18) | P1 | 9 | A | 2 | closed |
| [kept-answers](Design-kept-answers): The compiler answers every by-name, by-type and per-compile question from one kept, keyed answer, and a ladder per program dimension shows it | [#308](https://github.com/maxon-lang/maxon/issues/308) | P1 | 11 | A | 3 | closed |
| [determinism](Design-determinism): Compiler output, caches, allocation counts and reports are a function of the program: one environment gate, one source order key, and a table walk that names its order | [#311](https://github.com/maxon-lang/maxon/issues/311) | P1 | 7 | A | 4 | closed |
| [constants](Design-constants): A constant is declared once; a copy across a boundary no name crosses is sealed, read or pinned, and a gate refuses any other | [#53](https://github.com/maxon-lang/maxon/issues/53) | P2 | 3 | A | 5 | deferred |
| [generics](Design-generics): A generic body is judged once, from its bounds alone, and every instance the program writes or infers is judged once at one door | [#310](https://github.com/maxon-lang/maxon/issues/310) | P0 | 8 | B | 1 | closed |
| [map-string-cost](Design-map-string-cost): A stored element has one door per operation, reached alike from concrete, generic and library code: Map, String and hash cost what Go's do | [#82](https://github.com/maxon-lang/maxon/issues/82) | P1 | 10 | B | 2 |  |
| [structural-equality](Design-structural-equality): One verdict per type supplies equals, compare, hash and clone, and every door reads it; each Map and Set hashes under its own seed | [#312](https://github.com/maxon-lang/maxon/issues/312) | P1 | 8 | B | 2 |  |
| [runtime-entries](Design-runtime-entries): A runtime entry is one row of one table, read by the usage scan, the target check, the installers and the stdlib gates: no fact about it comes from its name's prefix | [#153](https://github.com/maxon-lang/maxon/issues/153) | P1 | 5 | B | 3 | closed |

Queues A and B run side by side, one session each; a queue takes its plans in turn order.
`map-string-cost` and `structural-equality` are one queue for one session: their stages wait on each other.

## Order across plans

- [map-string-cost](Design-map-string-cost) 7 waits on [structural-equality](Design-structural-equality) 4.
- [map-string-cost](Design-map-string-cost) 8 waits on [structural-equality](Design-structural-equality) 4.
- [map-string-cost](Design-map-string-cost) 8 waits on [structural-equality](Design-structural-equality) 5.
- [structural-equality](Design-structural-equality) 2 waits on [map-string-cost](Design-map-string-cost) 2.
- [kept-answers](Design-kept-answers) 7 waits on [generics](Design-generics) 7.
- [determinism](Design-determinism) 1c (deferred) waits on [map-string-cost](Design-map-string-cost) 1 and 6.
- #37 waits on [declaration-identity](Design-declaration-identity) 1 and 5.
- [ownership](Design-ownership) E1 and [generics](Design-generics) 3 both change `finishValueTry`: whichever lands second builds on the first.
- [declaration-identity](Design-declaration-identity) 1 changes the signature index widely: no other front-end stage runs beside it.

## Feature plans

A feature's stages are the sub-issues of its issue, which hold their state and what they wait on. They are in no queue.

- [simd](Design-simd): Vectors of 128 bits that a program holds, computes with, and reads from its arrays ([#1023](https://github.com/maxon-lang/maxon/issues/1023))
- [ui](Design-ui): [#1030](https://github.com/maxon-lang/maxon/issues/1030)
- [web-framework](Design-web-framework): Requests answered with pages made from the flow and views of the UI ([#1054](https://github.com/maxon-lang/maxon/issues/1054)), draft
- [wasm32-js](Design-wasm32-js): [#1024](https://github.com/maxon-lang/maxon/issues/1024)
