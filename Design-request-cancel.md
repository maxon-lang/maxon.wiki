# requestCancel() is public: a program asks a promise to stop and still awaits its outcome

STATUS: LANDED 2d0ad28f, 2026-12-23
REV:    1
BASE:   56c95354, 2026-12-23
Issue:  maxon-lang/maxon#788 (the feature and its name are the maintainer's decision)

## 1. The problem

`let p = async open(path)`, whose result is a `File`, cannot be stopped early: `p.cancel()` is E3017 because it would lose
the value, and `p.requestCancel()` is E3185 because only the library tiers may call it. Expected: the request is accepted,
the work's waits end early, and `await p` gives whatever the work gave, which the program ends.

## 2a. Source facts

- `maxon-bin/ast/builtins_functions.tsv:592-595`: the method's row, with its receiver by let and no result, then a `raw` row.
  The `raw` row generates `rawMemberSurface` (`ast/builtins_gen.maxon`), read only by `check/raw.maxon` (a direct call, and
  the witness of an interface's requirement). It is the only thing that keeps programs out.
- `runtime/strand.maxon:236-258`: the request exchanges `cancelled` into the coroutine's cancel word and ends the wait it is
  in. It frees nothing, takes nothing and does not touch the promise's owner. A reply's cell and a stop watch return at once.
  Every step is an atomic exchange, a compare-exchange or under a lock.
- The interpreter does the same (`maxon-bin/interp/strands.maxon`).
- `isComplete()` has the same shape and is public. A build without the `raw` row gave the two methods the same verdict in
  each place where both were tried.

## 2b. Spec surface

Four cases pin the refusal: `tests/errors/a-cancel-request-is-the-library-s`,
`tests/errors/a-cancel-request-meets-no-requirement-of-a-program-s-interface`,
`tests/errors/a-program-s-extension-of-promise-may-not-add-a-cancel-request` (its line 18), and
`specs/where-clauses.md` `error.an-interface-that-extends-the-one-a-cancel-request-would-meet-is-refused-too`.
`tests/library/a-cancel-request-leaves-the-promise-to-be-awaited` covers the outcomes from a library tier.

## 3. The approach

Delete the `raw` row. `requestCancel()` is then an ordinary method that reads its receiver, and the ownership rules that
already hold for `isComplete()` judge it. No new operation, error code, runtime entry or check.

What a program can do that the library never does, and what holds then (measured on a build without the row, native,
`--sanitize` and interpreted under seeds 0-19, unless said otherwise):

| Case | Rule |
|---|---|
| already awaited or cancelled / already moved | E3142 / E3102 |
| in a field, an array, a `Slots`, an `Option`, a union's payload; in `for p in ps` | accepted, in place |
| lent by a let or a `mutates` parameter | accepted; the owner still owes the await |
| a promise tied to data it was lent | accepted; the data stays lent until the await (E3102), and an exit without one is E3212 |
| a second request; a request to finished work | accepted, no effect |
| a request, then no await | E3213, as with no request |
| a request, then `cancel()` | accepted where the outcome is droppable, else E3017 |
| a service call's promise, `reply.later()`, a stop watch | accepted; the message runs on and its reply is awaited |
| an outer promise named in a parallel loop's body | E3963, as every use of one |
| a coroutine that runs a parallel loop or awaits another | the waits of that work end early too |
| a program's interface with `function requestCancel()` | met by `extension Promise implements` |

**Memory.** The request changes no owner, so the await is the one place that gives the value, on both outcomes. A
`FileWriter` opened before the request, and one opened after it, each closed once.

**Refused alternatives**

- A bound (`T implements` something): the call drops nothing, so a bound would refuse sound programs.
- E-code for a request to a service call: `Promise` has one type for both, so it would fall on generic code and on arrays of
  replies. The docs say that a message runs on, as they do for `cancel()`.
- Giving back whether the request came in time: the await tells it, and `isComplete()` asks it.
- Ending the lends at the request: the coroutine still runs and still reads them.

**Sound programs refused.** None by this change. The limits that every read of a promise has stay: `p.requestCancel` as a
method value (E9000), a closure that captures a local promise (E3141), an outer promise in a parallel body (E3963).

## 4. Files

`maxon-bin/ast/builtins_functions.tsv` and its generated file; `maxon-bin/fuzz/concurrent.maxon` and
`maxon-bin/fuzz/awaited.maxon`; the completion test of the language server; the tests of §6;
`docs/SUBSET.md`, `docs/LANGUAGE_REFERENCE.md` ("Cancellation and Dropped Promises"), `docs/STDLIB_REFERENCE.md`,
`docs/DIFFERENCES.md`, `RELEASE_NOTES.md` and its generated file. Nothing in `check/ownership*`, `check/lentplaces`, the
runtime or the finder of waits for the feature itself.

## 5. Obligations

`gate generate`. No new code, no runtime change, no seed. `wasm32-wasi` has no coroutines, so its cases are held out there
as every async case is. The release note is no breaking change: the call was refused before.

## 6. Acceptance

Each of these is red today with E3185 at the request:

1. `tests/run`: a result with a destructor and a `File`, asked to stop before the start, while asleep, once finished and
   twice, then awaited and ended once each; an error that holds such a value; a function that gives its own outcome.
2. `tests/run`: the request in a field, an array element, a `for`, a union's payload, and through a let and a `mutates`
   parameter; a tied promise; a coroutine that awaits another; one that runs a parallel loop.
3. `tests/run`: a service call's promise asked before and after its answer, and one answered by `reply.later()`.
4. `specs/where-clauses.md`: the refused interface case becomes a run case that calls through the bound.
5. `tests/errors`: E3142 after an await; E3213 for a request with no await; E3102 for a change of lent data after a request;
   E3963 in a parallel body; E3017 for a request and then a cancel of an undroppable result. The extension that declares
   the name keeps its E3006.
6. The fuzzer: the concurrent lane draws requests on promises of undroppable and droppable results, run natively against the
   interpreter; the ownership lane's cancelled case gains a request, after which a change of a lent place is E3102 until
   the await.

The language server's completion offers the method already; a test pins it.

## 7. Staging

ONE landing.

## 8. Open questions

None.

## 9. Amendments

- A closure that borrows a promise's holder, called from a parallel loop, may read and request; pinned by
  `tests/run/a-closure-that-borrows-a-holder-of-a-promise-may-ask-it-to-stop-from-a-parallel-loop`.
