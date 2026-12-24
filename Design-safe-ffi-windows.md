# Safe FFI, part 1: call a C library from Windows, with numbers and texts

**STATUS: APPROVED 2026-12-24**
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

**The section**, all words of 8 bytes, little endian:

| Offset | Word | Written by |
|---|---|---|
| 0 | layout version | program |
| 8 | kind of the message | both |
| 16 | index of the function, or of the library while opening | program |
| 24 | status of the reply | worker |
| 32 | `GetLastError` | worker |
| 40 | errno | worker |
| 48 | result word | worker |
| 56 | bytes of the returned text | worker |
| 64 | count of argument words | program |
| 72 | the argument words, then the texts that they lend, then the returned text | both |

A lent text is an offset in its argument word, with a bit in a mask word that follows the arguments; the worker turns it into an address. An address never crosses towards the program.

**The stub:** a function of the internal convention that takes the address of the argument words, and gives the result word. It clears errno, calls, then saves `GetLastError` first and errno second. It extends a narrow result by the C type: signed, unsigned, `bool` by its low byte. On Win64 argument `i` below 4 is in the word or float register of position `i`, and the others are on the stack above the 32 bytes of shadow.

## 5. Pieces

a the declaration; b the worker and the wait; c floats and the stubs; d the join; e the documents and the review. a, b and c run side by side. c may land first; the rest is one landing.

## 6. Acceptance

The 27 cases, the hostile worker and the golden test of the issue. Case 21 is written with an alias, since a parameter's type is a name.

## 7. Staging

One landing, with c before it if it is green alone.

## 8. Open questions

None. The points raised are approved: `bool` crosses and there is no `CBool`; `outOfRange(function)`; `crashed` for 0xC0000000 to 0xCFFFFFFF, 0x80000001 to 0x80000004 and 0xE06D7363, in one table with the reason; `exit` and errno of `ucrtbase.dll`; the program commits a range before it reads it; the directory of an absolute path is searched; a C function named `open`, `close` or `lastError` is refused with the advice to wrap it; the entry branch is a compile option that leaves other programs' bytes and cache keys alone; the worker has a process group of its own.

## 9. Amendments

None.
