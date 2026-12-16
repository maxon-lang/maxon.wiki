# One native sanitizer, `--sanitize`, checks the code that ships and replaces the interpreter

STATUS: proof layer landed
REV:    2
BASE:   fc5b7a556f1f

The issue: [maxon-lang/maxon#424](https://github.com/maxon-lang/maxon/issues/424), the ruling "the sanitizer's design". It fills the run-time half of [maxon-lang/maxon#583](https://github.com/maxon-lang/maxon/issues/583), whose compile-time verifier stays its own issue. [maxon-lang/maxon#353](https://github.com/maxon-lang/maxon/issues/353) item 2 reads `test --sanitize`. `MAXON_SANITIZE` joins the single table of runtime variables of [maxon-lang/maxon#708](https://github.com/maxon-lang/maxon/issues/708).

## 1. What the sanitizer is for

`maxon-bin/interp` runs a program's lowered IR against the memory model and reports 12 violation kinds:

- use after free, double free, leak, use of a moved value;
- exclusivity, stale borrow, ownership, data race (the domain rule);
- change to a frozen value, reference count;
- proven access out of range, read of an empty slot.

It also reports the FastTrack race oracle, deadlock, the four backpressure oracles (exactly once, sender order, progress, queue bound), trap and output parity with the executable, the free order (`--frees`, `// expect-free:`) and seeded schedules (`// schedules:`).

The memory model's rules are then implemented twice: as lowering plus the runtime, and as the interpreter's model of both. That model is a second runtime that must be taught every new operation. It cannot run what it does not model, it is too slow for compute-heavy specs, and it never runs the backend, the register allocator or the real runtime.

The sanitizer checks the code that ships, at the IR points that already say where every drop, move and access is, so each rule lives in one place.

## 2. The switch

`--sanitize` is one build flag.

- It is accepted wherever `--poison-freed` is: `build`, `execute` and `run`.
- On `spec-test` and `corpus` it is a runner flag: each program that passes natively is compiled again on a runtime prepared with the switch and run in its own `.spec-sanitized-` directory. A sanitizer report or a timeout fails the test. The output and the exit code stay the plain run's to judge. `test` takes the flag the same way.
- It is a runtime switch, `RuntimeSwitches.sanitizes`, so it is in every compile key through the generated digest alone.
- It works on every target, because the checks are IR and runtime Maxon.
- There are no sub-flags and no `#if` predicate.

## 3. The pass

The checks are made in two places, each the one place that already owns its decision.

**The IR pass, `opt/sanitize.maxon`.**

- It is not part of the optimizer. Each module's optimized code, refine's output, is its **inline source**: what callers inline, its leaf digest and its checked state. The pass runs on a copy of that final code, taken after the inline source is, and then the backend-order tail runs on the copy (`carries.arrange`, then `layout.lay`), the one function refine also ends with. The copy is what the backend emits and what `--emit-ir` and `--verify-ir` read. A plain build makes no copy.
- So the inline source and the checked state are never instrumented, and no optimizer, the module's own or a caller's, sees a check. Inlining decisions are a plain build's, and a sanitized build's verdict is about the code a plain build runs. Maxon instruments late, as Go and LLVM's sanitizers do, because the defects hunted are the optimizer's own.
- It runs only under the switch. The tier predicate applies to the module being emitted: a runtime-tier module is never instrumented, and a runtime-tier function inlined into a program function is checked as part of its caller.
- The check sites are a closed set over a `Buffer`, `StrBytes` or `Datum` data operand: `ElemAt`, `ElemAddrAt`, `ByteAt` and `WordAt`, and every `CallRuntime` still marked proven, checked by the requirements table. A word read is `WordAt`, never an add and a `LoadRaw`, so a `LoadRaw` is always the code's own raw read. An access with no such source is a compiler defect, and the pass panics on it.
- One set of generated tables. Each proven entry's collection operand, index operand and requirement (`indexBelow`, `nonEmpty`, `room` with its width) are a column of `ir/runtime_entries.tsv`; `--verify-ir` refuses a proven call whose entry has none, and the pass panics on one. The access names and the report's detail texts are `access` and `detail` rows of `backend/abi.tsv`. The interpreter, the pass and the door all read them.
- The empty-slot check follows every `ElemAt` whose `Filled` is set. It tests with the predicate lowering uses for an empty place, the one predicate, not a copy of it. CSE compares `Filled` like every other flag.
- A failed test branches to a trap block, built by the mechanism that `expand` uses, so a passing test costs one compare and one branch.

**The runtime hooks, `runtime/sanitize.maxon`.** They are settled through `ir.settledSwaps` exactly as `--poison-freed` is.

## 4. The door

One report form ends the program.

- The first report ends the program through the fatal door: the claim, the line, then every green thread's listing. The fatal door and the sanitizer's share one listing call.
- The exit code is 66, a `const` row of `backend/abi.tsv`, `sanitizerExitCode`.
- The first line is `sanitizer: <kind> at <function>[ (<file>:<line>:<col>)]: <detail>`. The detail texts are the interpreter's. Later layers add `freed at:` and `allocated at:` sections.
- The kind names are the interpreter's, from one generated table that the runtime, the compiler and `violationName` all read.
- `--sanitize` does not force debug info.

## 5. The runner predicate

One predicate in `driver/` reads a run's exit code and its first stderr line and gives the report, or none. The spec runner and the corpus runner both use it, so no runner decides for itself what a report is.

## 6. A plain build carries nothing

Without `--sanitize`, a build carries no code, branch or call of the sanitizer. A spec in the shape of the poison spec's "carries no call" pins it. Sanitized heap figures never differ from the plain build's.

## 7. The plants

A compile option that only tests set, never the command line, mutates the lowered IR, at the point where the interpreter's copy is kept and before the optimizer, since the interpreter runs only lowered IR. A defect is planted in the IR or the runtime, never in source. A plant with the build cache panics. Each plant's end-to-end test asserts four things:

- the plant is silent without `--sanitize`;
- the sanitized build reports the right kind, with exit code 66;
- `interp.run` on the same planted IR reports the same kind;
- the unplanted program is clean under `--sanitize`.

## 8. The spec lane

The spec lane runs sanitized native code and no longer runs the interpreter.

- `spec-test --sanitize` replaces `spec-test --interpret`.
- The `native` skip row kind and the `<!-- native: -->` lines are gone: every spec runs sanitized, including the cases that were not modelled, and those with `procs:` and `preempt:`.
- Every report a sanitized spec or corpus run makes is a defect in the program or the compiler, or a false positive of the pass. Both are fixed.
- The MCP `spec_test` tool's `interpret` argument is `sanitize`.

## 9. The layers, in landing order

| Layer | What it checks | State |
|---|---|---|
| Proof | proven access out of range, read of an empty slot | landed |
| Heap | per-box metadata, poison, quarantine, double free, reference-count underflow, freed-while-held, leaks | designed |
| Access | each managed load and store against a page map, the box and its state | designed |
| Ownership | owner words, exclusivity, freeze marks | designed |
| Concurrency | the domain rule, FastTrack, randomised scheduling, the backpressure oracles | designed |

**Heap.**

- Per-box metadata outside the box: state, type, size, the allocation site, and the free site and reason.
- Freed boxes are poisoned, and a FIFO quarantine with a byte cap holds them.
- Double free, reference-count underflow and freed-while-held are reported at the doors.
- Leaks name each box's type and allocation site.
- `MAXON_SANITIZE=frees=1` logs every free, in place of `interp --frees`.
- `HeapStats` reads the plain build's figures.

**Access.**

- Each managed load and store is checked against a page map, then the box, then its state.
- An address-taken slot lives in a sanitizer box.
- Each structural change of an array moves its buffer, so a stale address is a `stale borrow`.
- A null base is `use of a moved value` or `read of an empty slot`.

**Ownership.**

- Owner words give `ownership`.
- `exclusivity` is checked at calls from `ir.paramWordAccess`, by walking owner chains.
- Freeze marks make a store to a marked box `change to a frozen value`.

**Concurrency.**

- The domain rule, after the first freeze, send or spawn.
- FastTrack over a lazy per-granule shadow.
- Randomised scheduling with seeded preemption at hooks (2, 8 or 64 bursts). With `MAXON_MAX_PROCS=1` and `MAXON_SANITIZE=seed=N`, a run is a function of its seed.
- The backpressure oracles are checks in `runtime/service.maxon`, reported as kind `backpressure`.

## 10. When `maxon-bin/interp` goes

`maxon-bin/interp` is deleted in the landing where all four hold.

1. No runner calls it: the spec lane, the corpus (with `// schedules:` and `// expect-free:`), `maxon test` and all four fuzz lanes run sanitized native code.
2. A mutation gate covers every report. Each of the 12 kinds, the race oracle, the four backpressure oracles and deadlock has a defect planted in the IR or the runtime, never in source. The sanitizer reports each plant under the same kind, and the plant runs silent without `--sanitize`. While the interpreter lives, each test also asserts that it reports the same kind.
3. A verdict diff over the corpus and 2,000 fuzz programs per generator, under every applicable plant, shows zero misses. Each extra report is shown to be a real defect, fixed, or a false positive, fixed.
4. Every rule-pinning case of `interp.maxtest`, `race.maxtest`, `oracles.maxtest` and `strands.maxtest` has a sanitizer counterpart, and the commit message lists the map.

That landing also removes `maxon interp`, `driver/interp.maxon` and the `keepsLowered` path, every `// native-only` and `native` spec directive, `fuzz --native` and the `unmodelled` outcome.

## 11. What the design rules out

- a second implementation of the runtime or the model;
- sub-flags, and a sanitizer `#if` predicate;
- LLVM's sanitizer runtimes: nothing outside the repository, and per-box checks are cheaper than per-byte ones;
- instrumenting the runtime tier;
- sanitized heap figures that differ from the plain build's;
- continuing past a report;
- retiring the interpreter on any condition looser than the four above;
- a sanitizer-exempt directive, except where the program's subject is something the sanitizer changes by design, each named with its reason.

## 12. Precedent

- Go: `-race` (compiler-inserted calls into a runtime, a randomised scheduler, `GORACE`, exit code 66), and `-asan` and `-msan`.
- Clang: ASan (quarantine, poison, fake stacks), MSan, TSan, UBSan (inline checks), LSan.
- Swift: dynamic exclusivity enforcement.
- FastTrack: Flanagan and Freund, 2009.

Rust keeps Miri because native code erases provenance. Maxon's IR keeps ownership explicit, so nothing abstract is lost, and condition 3 of section 10 measures that claim rather than assuming it.

## 13. Amendments

2026-12-15, amended FACT (section 3; #424's ruling 2(a)): the pass is not the last phase of refine. Refine's output is the inline source, so a pass inside it would put checks in what callers inline and in the checked state, and its digests would differ from a plain build's. The pass runs on a copy of the final code after the inline source is taken, then `carries.arrange` and `layout.lay`; no optimizer, the module's own or a caller's, sees a check. The tier applies to the emitted module. The check sites are `ElemAt`, `ElemAddrAt`, `ByteAt`, `WordAt` and proven calls by the requirements table, with one set of generated tables. Plants are lowered-IR mutations (section 7).
