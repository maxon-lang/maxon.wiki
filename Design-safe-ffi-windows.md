# Safe FFI, part 1: call a C library from Windows, with numbers and texts

**STATUS: LANDED 74e3c2f103** (with 83ea1f05 and bff8eb5b before it)
REV: 1
BASE: 4a1175b1, 2026-12-24

The goal, the rulings, the acceptance cases and the documents owed are in maxon-lang/maxon#997, under the decisions on #995. This page holds what the survey of the code adds.

## 1. Problem

`foreign type` is a syntax error today, so every new case is red for that reason. No target passes a float to a host function, and no process of the program's own image is started on Windows.

## 2. Facts

**Declaration**
- A type takes no `has` clause today; only a service does (`Maxon.g4:207`, `atServiceHas`). Contextual words are `Name` tokens with a predicate, so `foreign` and `library` stay names elsewhere.
- No `FuncDecl` without a body exists. Passes that read a body: missing return, effects, waits, reads, divergence, the balance of `#if` arms (`syntax/branchblocks.maxon`), recovery after a syntax error (`keywordAfterModifiers`), the language server's blocks.
- An implicit `throws` has a precedent: a test gets `TestFailure` (`check/functions.maxon:289`), with its module dependency in `resolve.maxon` and `project/libscan.maxon`.
- A type is linear when its entry has a destructor (`ast/capabilities.maxon:82`). E3919 names none (`check/context.maxon:1920`, `:2017`).
- An alias has its identity by declaration; `libraryTypeNamed` (`check/services.maxon:271`) finds one of a library module, `ast.isSubtypeOf` its subtypes. `typealias X = bool` is refused (E2015).
- A runtime entry raises errors without payloads only, so `ForeignError` is thrown by library code from a status.

**Worker**
- The entry (`backend/entry.maxon:249`) sets the thread's context, the heap handle and the standard streams, then `emitFaultHandlerSetup` suppresses the dialogs and registers the handlers. The role branches between those two. Runtime code runs there without scheduler, hash state or processor features.
- `reaperAtStart` runs after the handlers, so it cannot serve this role.
- `createChild` (`runtime/subprocess.maxon:2024`) has a handle list of three. `jobLimitsSet`, `processImageName`, `attributeSet` and the section functions of `sharedmemory.maxon` are used as they are.
- Missing import: `LoadLibraryExW`.
- `enterBlocking` and `exitBlocking` do nothing off a green thread, and a call that returns while the program ends stops in `exitBlocking`.

**Stubs**
- A call by address passes words only (`isel_x64.maxon:438`). A stub per signature has a precedent in `emitAsyncThunk` (`backend/routines.maxon:2235`), which the link keeps once.
- Runtime code calls a stub by `__Raw.callCode1`.
- Data cannot hold a code address, but the link fills words with offsets (`linker.maxon:933`) and builds a table from what is live (`WaitNameTable`).
- Every value is a 64-bit word and a float is a double's bits. The forms `cvtsd2ss` and `cvtss2sd` are missing.

## 3. Approach

A foreign function is a function entry whose body is the property "foreign", closed, so that each pass names it. Its lowering marshals the arguments into the section and calls the runtime, which signals the worker and waits; library code turns the status into a typed error. The worker runs a stub made for the signature.

**Refused:** a body that the parser writes for each foreign function (its errors would point at text nobody wrote); stubs selected as IR (the register allocator would have to learn floats by position for one caller); a list of functions from the checker (it knows what is called, not what `main` reaches).

## 4. What the pieces share

**The section**, words of 8 bytes, version 1, 1 GiB reserved:

| Offset | Word |
|---|---|
| 0 | layout version |
| 8 | kind: load 1, look up 2, call for a word 3, call for a text 4, close 5, reply 6 |
| 16 | index of the function, or of the library |
| 24 | status |
| 32 | `GetLastError` |
| 40 | errno |
| 48 | result word; for a text only null (0) or not null |
| 56 | bytes of the returned text |
| 64 | count n of the arguments |
| 72 | n argument words, then ceil(n/64) mask words that say which are lent texts, then a word with the request's end |

The lent texts follow, each with its terminator, on a word. The returned text stands at the request's end, a place that the program takes from its own memory. No address crosses towards the program. Statuses: ok 0, nullText 1, notFound 2, tooLarge 3, holdsZero 4, crashed 5, exited 6, ended 7, notStarted 8. A malformed reply ends the worker, as crashed with 0xC000003E.

**The stub:** a function of the internal convention that takes one word, the address of a record in the worker's own memory: the C function's address, errno's address, `GetLastError` and errno after the call, then the argument words with the lent texts as addresses. It gives the result word. It begins `push rbp; mov rbp, rsp` and keeps rbp through the call. The table of the stubs is code, one jump of 8 bytes for each function.

**Unwinding:** the worker registers one unwind entry for the whole image (`RtlAddFunctionTable`), which describes that frame. Without it a fault in C ended the process with 0xC0000409.

## 5. Pieces

a the declaration; b the worker and the wait; c floats and the stubs; d the join; e the documents and the review. a, b and c run side by side. c may land first; the rest is one landing.

## 6. Acceptance

The 27 cases, the hostile worker and the golden test of the issue. Case 21 is written with an alias, since a parameter's type is a name.

## 7. Staging

One landing, with c before it if it is green alone.

## 8. Open questions

None. The points raised are approved: `bool` crosses and there is no `CBool`; `outOfRange(function)`; `crashed` for 0xC0000000 to 0xCFFFFFFF, 0x80000001 to 0x80000004 and 0xE06D7363, in one table with the reason; `exit` and errno of `ucrtbase.dll`; the program commits a range before it reads it; the directory of an absolute path is searched; a C function named `open`, `close` or `lastError` is refused with the advice to wrap it; the entry branch is a compile option that leaves other programs' bytes and cache keys alone; the worker has a process group of its own.

## 9. Amendments

- 2026-12-24, the maintainer: a library is found the way Windows finds it. The worker calls `LoadLibraryExW` with the name as written and no flags, so the current directory and `PATH` are searched in Windows' order, and a relative path with a directory is legal. This replaces the search rule approved in section 8. The worker has the current directory and the environment that the program has at `open`.
- 2026-12-24, as built: a death of the worker during a load or a look-up is `workerNotStarted(reason)`; a malformed reply ends the worker as crashed with 0xC000003E; a method with `destructs self` in a foreign type is refused; a returned text is not checked for UTF-8; a call blocks its green thread, coroutines included, as a read of a file does; the worker leaves Ctrl-C and Ctrl-Break to the program.
