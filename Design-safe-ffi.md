# Safe FFI (maxon-lang/maxon#995): the design

Status: decided by the maintainer (section 13). Read against main at 1b0e6b109.
Sections 1 to 3 are what a user sees; 4 to 9 how it works; 10 the evidence; 11 what was refused; 12 the tasks; 13 the
maintainer's rulings; 14 what is verified and what is assumed.
Callbacks (section 4) are on main for x64 Windows and x64 Linux (49baf5f1). Callbacks on arm64, macOS and Linux,
are separate work: [Design-safe-ffi-callbacks-arm64](Design-safe-ffi-callbacks-arm64).

## 0. What it is for

- **Safe FFI interfaces with a legacy library that for some reason cannot be implemented again in Maxon.** It is not a road for ordinary work.
- **A call is a large piece of work**, so its overhead is trivial. The cost is accepted, and nothing in this design exists only to make a small call faster.
- **Many small calls are made one large call by the user**, in a small C library of their own that makes them and is called through safe FFI. It is a main use of static libraries (7.1). The documentation shows it with an example:

```c
/* prices_all.c: a million small calls, made one */
#include "legacy_prices.h"
double total_of_file(const char *path) {
	double sum = 0;
	legacy_list *list = legacy_open(path);
	for (int i = 0; i < legacy_count(list); i++) sum += legacy_price(list, i);
	legacy_close(list);
	return sum;
}
```

The same file is the answer to whatever this design leaves out because C says it better: unions, bit fields, packed records, variadic functions, one symbol used with several signatures (`objc_msgSend`), a callback on a real-time thread.

## 1. The design in one page

- A C library is declared as a **foreign type**. A value of it is one **worker process** with the library loaded in it.
  `open()` starts the process, `close()` ends it, and forgetting the close is E3919, as for a file.
- C code never runs in the program's process. Nothing it does to memory reaches Maxon. A crash, an `exit()` or a hang
  that is ended becomes a typed error thrown by the call.
- Every call through the value runs on the **main thread of the worker**, one at a time, in order. That fits libraries
  that want one thread, and macOS, whose UI wants the main thread.
- A **callback** is an ordinary Maxon function. C calls a stub in the worker; the stub asks the program; the green
  thread that is waiting in the call runs the function and sends the answer back. No C frame is ever on a Maxon stack.
- A callback's first parameter is the library value itself, lent `mutates`. Through it the callback makes nested calls and
  reaches the program's own state, which the foreign type may hold in a field.
- What crosses is decided by Maxon's own parameter conventions. No pointer syntax is added.
- WebAssembly refuses it by name (E3104).
- **There is no in-process mode. That is a rule of the language:** Maxon is safe, and no option, clause or flag lets C into the program's process.
- Libraries are dynamic or static. A static one is linked into the executable and runs in the worker all the same (7.1).
- `maxon safeffi` checks declarations against the library and its header, and writes them from a header (9.1).

The isolation is of **memory and of the process's life, not of rights**. The worker runs as the same user, with the
same files and network. It is no sandbox (section 8).

## 2. The language

### 2.1 New syntax, all of it

```text
[export|public] foreign type Name [uses App] has library <constant>
	<fields, aliases, methods, as in any type>
	[export|public] foreign function cName(parameters) [returns T]
end 'Name'

[export|public] foreign pointer Name
```

- `foreign` is a word only before `type`, `function` and `pointer`, as `lazy` and `frozen` are words in one place
  (docs/LANGUAGE_REFERENCE.md:272-307). `library` is a word only after the `has` of this clause. No reserved word is added.
- `has library` takes a constant: a `String`, or an array of them, loaded in order into the one worker. A constant can
  stand under `#if os(...)` and be replaced with `--define`, so names that differ by system need no new rule. A name that ends in
  `.lib` or `.a` is a static library, any other a dynamic one (7.1).
- `foreign function` has no body and no `end`. Its name is the C symbol.
- It implicitly takes `mutates self`, and every call of it can fail, so it is written with `try`, as a send to a service
  is with no `throws` on the message. Without `try` it is E3057.
- A foreign type may declare ordinary methods with bodies. A binding wraps status codes into typed errors there.

The compiler supplies `open(...)`, which takes the fields in order, and `close(destructs self)`. A foreign type is linear
like any type with a destructor.

### 2.2 qsort with a comparison callback

```maxon
#if os(Windows)
	let cLibrary = "ucrtbase.dll"
#elseif os(Linux)
	let cLibrary = "libc.so.6"
#else
	let cLibrary = "/usr/lib/libSystem.B.dylib"
#endif

typealias CIntArray = Array with CInt

// The layout of a C int behind a pointer.
type Cell
	export let value as CInt
end 'Cell'

typealias Compare = function(mutates Libc, Cell, Cell) returns CInt

foreign type Libc has library cLibrary
	foreign function qsort(mutates values CIntArray, count CSize, width CSize, compare Compare)
end 'Libc'

function main() returns ExitCode
	var c = try Libc.open() otherwise return 1
	var values = CIntArray from [5, -3, 9, 1]

	try c.qsort(values, count: 4, width: 4, compare: function(_, a, b) gives -1 if a.value < b.value else 1) otherwise (e) 'failed'
		print("qsort: {e}\n")
	end 'failed'

	for v in values 'each'
		print("{v}\n")
	end 'each'

	c.close()
	return 0
end 'main'
```

C calls a program on x64-windows and x64-linux. A program built for more targets has its callbacks under `#if`.

### 2.3 A Win32 window with a window procedure

```maxon
foreign pointer Window
foreign pointer Canvas

type WindowClass // WNDCLASSW
	export let style as CUint
	export let procedure as ForeignPointer
	export let classExtra as CInt
	export let windowExtra as CInt
	export let instance as ForeignPointer
	export let icon as ForeignPointer
	export let cursor as ForeignPointer
	export let background as ForeignPointer
	export let menu as Option with WideText
	export let name as WideText
end 'WindowClass'

type Message // MSG
	export let window as ForeignPointer
	export let kind as CUint
	export let wide as CUint64
	export let long as CInt64
	export let time as CUint32
	export let x as CInt32
	export let y as CInt32
	export let private as CUint32
end 'Message'

typealias Procedure = function(mutates Win32 with Screen, Window, CUint, CUint64, CInt64) returns CInt64

foreign type Win32 uses App has library ["user32.dll", "gdi32.dll"]
	export var app as App

	foreign function RegisterClassW(class WindowClass) returns CUint16
	foreign function CreateWindowExW(extended CUint32, class WideText, title WideText, style CUint32, x CInt, y CInt, width CInt, height CInt, parent Option with Window, menu ForeignPointer, instance ForeignPointer, parameter ForeignPointer) returns Window
	foreign function DefWindowProcW(window Window, kind CUint, wide CUint64, long CInt64) returns CInt64
	foreign function GetMessageW(sets message Message, window Option with Window, first CUint, last CUint) returns CInt
	foreign function DispatchMessageW(message Message) returns CInt64
	foreign function DestroyWindow(consumes window Window) returns CInt
	foreign function PostQuitMessage(code CInt)
end 'Win32'

type Screen
	export var clicks as Clicks

	static function create() returns Self
		return Self{clicks: 0}
	end 'create'
end 'Screen'

let messageDestroy = 0x0002 as CUint

let messageButtonDown = 0x0201 as CUint

let overlappedVisible = 0x10CF0000 as CUint32

let useDefault = -2147483648 as CInt

function onMessage(mutates win Win32 with Screen, window Window, kind CUint, wide CUint64, long CInt64) returns CInt64
	if kind == messageDestroy 'over'
		try win.PostQuitMessage(0) otherwise ignore
		return 0
	end 'over'

	if kind == messageButtonDown 'click'
		win.app.clicks = try win.app.clicks + 1 otherwise win.app.clicks
	end 'click'

	return try win.DefWindowProcW(window, kind: kind, wide: wide, long: long) otherwise 0
end 'onMessage'

function runWindow(mutates win Win32 with Screen, consumes procedure ForeignPointer) throws ForeignError
	let name = WideText.from("maxon")
	_ = try win.RegisterClassW(WindowClass.of(procedure, name: name))
	let window = try win.CreateWindowExW(0, class: name, title: name, style: overlappedVisible, x: useDefault, y: 0, width: 640, height: 480, parent: Option.none, menu: ForeignPointer.none, instance: ForeignPointer.none, parameter: ForeignPointer.none)
	window.abandon() // Windows destroys it when its user closes it

	while true 'messages'
		var message as Message
		let more = try win.GetMessageW(message, window: Option.none, first: 0, last: 0)
		if more <= 0 then break
		_ = try win.DispatchMessageW(message) // onMessage runs in here
	end 'messages'
end 'runWindow'

function show(mutates win Win32 with Screen) throws ForeignError
	let procedure = try win.keep(onMessage as Procedure) // C keeps this one, so it has an end of its own
	try runWindow(win, procedure: procedure.pointer()) otherwise (e) 'failed'
		try win.release(procedure)
		throw e
	end 'failed'
	try win.release(procedure)
end 'show'
```

(`WindowClass.of`, a factory that fills the other fields with zero, is left out.) `main` opens it with `Win32.open(Screen.create())`, calls `show`, prints `win.app.clicks` and closes it. The program stands
under `#if os(Windows)`. `show` releases the `Kept` also where the window fails: a way out that still holds it is E3919.

A frame is drawn on `WM_PAINT` with `StretchDIBits(..., bits: win.app.frame, ...)`, the frame being a `ByteArray` of
the program: one copy, 0.1 to 1 ms for 8 MiB (section 10).

### 2.4 sqlite with an open and a close

```maxon
foreign pointer Database
foreign pointer Statement

public enum SqlError implements Error
	refused
	libraryLost
end 'SqlError'

foreign type Sqlite has library sqliteLibrary
	foreign function sqlite3_open(path String, sets db Database) returns CInt
	foreign function sqlite3_close(consumes db Database) returns CInt
	foreign function sqlite3_prepare_v2(db Database, sql String, bytes CInt, sets statement Statement, tail ForeignPointer) returns CInt
	foreign function sqlite3_step(statement Statement) returns CInt
	foreign function sqlite3_column_text(statement Statement, column CInt) returns Option with String
	foreign function sqlite3_finalize(consumes statement Statement) returns CInt
end 'Sqlite'

function printNames(mutates sqlite Sqlite, db Database) throws SqlError
	var statement as Statement
	let status = try sqlite.sqlite3_prepare_v2(db, sql: "select name from people", bytes: -1, statement: statement, tail: ForeignPointer.none) otherwise throw SqlError.libraryLost
	...
	_ = try sqlite.sqlite3_finalize(statement) otherwise throw SqlError.libraryLost
end 'printNames'
```

Leaving out the `sqlite3_finalize` is E3919, whose message names the foreign functions that consume a `Statement`. No one
declares a destructor: **a foreign pointer is ended by any foreign function that `consumes` it**, or by `abandon()`,
which says on purpose that C ends it, or that it dies with the worker.

## 3. What crosses

### 3.1 The rule

The conventions of docs/LANGUAGE_REFERENCE.md ("Parameter Conventions", 8239) decide what C gets:

| Written | A scalar | A record of C types | An array of C types | A foreign pointer | A function |
|---|---|---|---|---|---|
| lent (none) | by value | `const T *` | `const T *` | the pointer | callback, for this call only; no word |
| `mutates` | `T *`, in and out | `T *`, in and out | `T *`, in and out | refused | a callback that changes what it captured (its type `mutates captures`); any other is refused |
| `sets` | `T *`, out | `T *`, out | refused: C cannot size it | `T **`, out | refused |
| `consumes` | refused | **by value** | refused | the pointer, which ends | refused: use `keep` |
| result | by value | by value | refused | by value | refused |

A lend is an address and a move is the value itself, which is what these words mean in Maxon already.

### 3.2 The types

- **Scalars** carry their C width by name, never by a guess from the range: `CInt8` to `CInt64`, `CUint8` to
  `CUint64`, `CInt`, `CUint`, `CLong`, `CUlong`, `CSize`, `CFloat`, `CDouble`, `CBool`. They are ordinary ranged aliases of a
  module of the library, `foreign`; those whose width differs by target stand under `#if` (`CLong` is 32 bits on Windows).
  A subtype declared `implements CInt` crosses as a `CInt`; its range is checked on arrival. An alias that names no
  C type is refused, and the error names the C types that fit. A range with no
  negative value is refused today under a signed C type (E3178, compiled here); maxon-lang/maxon#1008 lifts that, since most of C's `int`s are never negative.
- **Records**: an ordinary `type` whose every field crosses, with C's natural layout of the target. Maxon keeps such a
  record at 8 bytes a field (LANGUAGE_REFERENCE.md:1742), so the stub converts; the user never sees the difference.
  Unions, bit fields and packed layouts are refused: a fixed array of bytes stands for them, or C of the user's own.
- **Fixed arrays**: `FixedArray with 32 CUint8` in a record is `uint8_t[32]`.
- **Text**: a lent `String` is `const char *`, UTF-8 with a terminator; `WideText`, made with `WideText.from(text)`, is `const wchar_t *` for Win32. Text with
  a zero byte inside throws `textHoldsZero` before the call. A result is copied by the stub before the reply. In a
  record that is lent, a text is a pointer that is valid during the call.
- **Null**: `Option with T` for a pointer, text or record that may be null. Null where the declaration has no `Option`
  throws `nullPointer`, so an unset pointer never travels as a valid one.
- **Buffers that C fills**: `mutates` an array of the size C may write. C never changes its count. The binding cuts it to
  the length that C returned.
- **Memory C keeps**: the worker's own, by `lib.allocate(bytes)`, which gives a linear `ForeignBlock` with `write`, `read`, `pointer()` and an
  end in `lib.free(block)`. Maxon copies in and out of it with checked bounds and never holds a view of it.
- **`ForeignPointer`** is a bare address of the worker, copied freely, for fields and `void *` parameters. Maxon cannot
  read through it. `lib.read(pointer, count)` has the worker read it; a wrong address crashes the worker alone.
- **errno and GetLastError**: the stub sets errno to 0 before the call and saves both right after it, before anything else
  runs in the worker, as cgo's two-result call does. `lib.lastError()` gives the last call's, with no round trip.
- **Variadic functions** are refused. Apple's arm64 passes variadic arguments on the stack (backend/targets.tsv:94), so a
  `printf` declared as an ordinary function would be right on three targets and silently wrong on the fourth. That cannot be detected
  from the declaration, so the documentation says it: call one from C of your own. `maxon safeffi check` finds it from the header.

### 3.3 A pointer's owner

A foreign pointer value is the address and the number of the worker it came from. Passing it to another worker, or to one opened
later, throws `pointerOfAnother`. It cannot be dropped. After a crash, a call that consumes it still ends it, though the
call throws; `abandon()` ends it with no call. In a callback a pointer is lent, so it cannot be kept (E3900); its
`pointer()` can. It compares with `==`.

## 4. Callbacks

### 4.1 Which function, and which state

A callback's type is a function type whose first parameter is `mutates` its foreign type. C does not see that parameter. This is what wasmtime
calls `Caller`: the host function gets the instance and the host's own state in one value. Maxon needs it more than
Rust does:
- a closure is one expression, and a named function captures nothing (LANGUAGE_REFERENCE.md, "Closures"), so state must arrive as a parameter;
- the library value is lent to the call while C runs, so a closure cannot also capture it (E3186).

A callback cannot swap the library for another: the value it is lent is never replaced whole. Moving it out of the
`mutates` place is E3900, and assigning over it is E3919, since the type is linear.

**The parameters after the first are what C gives**, with no convention: the function gets a copy. Each is a number, a
`bool`, a record that C passes a pointer to, a text, a `ForeignPointer`, a foreign pointer, or an `Option` for null. An
array is a `ForeignPointer`, since C gives no length. **The result** is nothing, a number, a `bool`, a record by value, a
`ForeignPointer` or a foreign pointer.

**Refused (E3934):** a record that C passes to the callback by value, and a text or an array as a result. A function type
is no field of a record: the field is a `ForeignPointer`, which takes `pointer()` of a kept function.

**What crosses is checked.** A number out of its type's range, a null without an `Option`, or another worker's pointer ends
the worker, since C waits for an answer and there is none. An integer result crosses as a whole word, extended as its type
is, also where the type is narrow: C may read more of the register than the type has.

One rule is added: **the lent arguments of a foreign call are read before the call begins**, so they may be parts of the
library value's own fields (`bits: win.app.frame`). They are copied into the shared section first, so a callback that changes
the frame meanwhile changes nothing that C reads. A `mutates` or `sets` argument may not be such a part (E3186).

### 4.2 For one call, or kept

- A function passed directly is for **that call only**: a named function, a closure or any function value. A closure
  borrows a parameter, `self`, a match binding or a loop variable, as one given to `sortBy` does. Any other local that owns
  something it takes whole. A `mutates captures` closure also borrows a `var`; C may not enter it again while it runs.
- `lib.keep(f)` gives a `Kept`, which C may hold until `lib.release(kept)`. Both take `try`. C gets `kept.pointer()`, a
  `ForeignPointer`. A `Kept` is linear: forgetting it is E3919. What is kept is a named function, or a closure written in
  the call of `keep`, which owns what it captures. A `Kept` field or parameter takes `keep(f as Name)`. A foreign type has
  no field of a `Kept` (E3935): it lies beside the library value.
- A function may be released while it runs. C may not call it from then on, and what it captured is dropped when its last
  run returns.
- C that calls either one after its end has a stale pointer. There is no right answer to give it, so the worker is ended and the
  call that C ran in throws `callbackEnded`, naming the callback's type.
- A library value gives C at most 1,024 functions at a time. With none left, `keep` or the call throws `callbacksFull`, and
  C is not called.

### 4.3 Who runs it, and when

**The green thread that holds the library value runs every callback, and only while it is in a call.** So:

- **During a call:** the call's wait takes the request, runs the function and answers. Nested calls and callbacks to any depth
  are the same loop again. A nested call runs on the C thread whose callback is being answered, on top of its frames, as a C caller expects.
- **C calls back on the thread that the call runs on.** Fibers of that thread may call too: their functions are answered in
  the order of one stack, the last one called first.
- **A signal handler** may call back while C runs, on whatever stack it runs, and at no other time.
- **A child of `fork` or `vfork` may not call back.** There is no program to answer it: the call ends that process, and the
  worker goes on.
- **From a thread the library made:** refused today. The worker is ended and the call throws `protocolBroken`. T5 serves such
  a thread: its request waits until the program is next in a call, and while the program waits in a call on one C thread,
  requests of the others are answered too, so a C thread that is joined in that call cannot deadlock on its callback.
- **With no call going on** (T5, not built): `lib.serve(deadline)` waits and answers callbacks. A program built on library
  threads loops on it, usually in a green thread or service of its own.

Callbacks therefore never run at once with each other or with the code around the call, and need no locks. The alternative, cgo's (a C thread
gets a new goroutine), needs shared state, which Maxon does not have.

**Order** (with T5's threads): requests of one C thread in their order; between C threads, as they arrive.

**What a callback may do** depends on how C was given it.
- A function for one call, named or closure, is checked as the caller's code, as `sortBy`'s is. It may await a service's
  reply where the caller may: nobody but the waiting caller holds the library value, so nothing can wait for ever by that.
  In a message the caller holds its service, so there a function that may wait on another party is E3221.
- A kept function may run in any later call, a message's among them, so it is held to a message's rules where it is kept
  (LANGUAGE_REFERENCE.md, "Holders Never Wait"). It waits on no other party (E3210), what it sends names a backlog policy
  (E3957), and it calls nothing that the check cannot see (E3221).


### 4.4 When it goes wrong

| What happens | Result |
|---|---|
| the callback panics | the program ends, as any panic does; the worker ends with it |
| the callback throws | cannot be written: a function type has no `throws` (E3101). It returns what C understands as failure, and may note its error in the state |
| the callback is slow, or parks | C waits. The program's other green threads run. For a window, the window does not redraw meanwhile |
| its service is asked to stop | nothing at once: the running message ends first, and the state's `finish` closes the library |
| C leaves the callback by `longjmp` | the worker is ended and the call that C left throws `protocolBroken`. Until then the function may run again at each call back. No answer of C's is taken |
| an exception, or glibc's forced unwind (`pthread_exit`, a cancel), leaves the callback | the worker is ended before a frame of the program is left, and the call throws `protocolBroken` |
| musl's `pthread_exit` within a callback | it unwinds nothing: `exited(0)` |
| C gives, or the function returns, what does not fit | the worker is ended: `outOfRange`, `nullPointer`, `pointerOfAnother` or `tooLarge` |
| a thread that C made calls it, a real-time one too (audio) | `protocolBroken` today. With T5 it works, with no promise about time; C of the user's own should feed that thread |

**How a jump is seen.** A jump unwinds nothing and gives no sign. A callback that C left is known later, in one of two ways:
a new callback's record overlaps its record, or C returns from the outer call with another depth of callbacks than it began
with. Stack bounds are not used.

**The entries.** C calls the program through the same slots on x64 Windows and x64 Linux. The entries save the registers that
C's callee keeps and tell where they are, so that a walk from a callback finds C's frame. On Linux the image describes its
frames in `PT_GNU_EH_FRAME` ([Design-safe-ffi-linux](Design-safe-ffi-linux), section 10).

## 5. Threads, sharing and order

- **One worker for each value.** Two values are two processes, side by side, and isolated from each other. That is how a program runs C
  on several cores.
- **Several libraries that pass pointers to each other** are named in one `has library`, since a pointer means something in one process only.
- **Many green threads, one library:** a service holds the value and the others send it messages. This is how Maxon shares
  everything (LANGUAGE_REFERENCE.md:7952), and it gives the order. A foreign value may be moved into a service, but not shared by a parallel loop: a call takes it `mutates`.
- A call waits as cgo's does: a system wait inside `enterBlocking`/`exitBlocking` (runtime/green.maxon:1132-1200, Go's
  `entersyscall`), so the monitor hands the processor to other work. One OS thread is held for each call that is waiting.
- **A call does not spin.** Only a running callback does: C waits up to 20 us for its answer before it sleeps, and the program
  as long for the next request after an answer, never with one processor. A library that calls back 100,000 times, as a sort does, needs it: a `qsort` of 10,000 numbers takes about 40 ms on Windows and 150 ms on Linux, and more than a second without it.
  While a callback runs, the green thread is not blocked.
- **Limit, said plainly:** while `GetMessageW` waits, no other green thread can call that library. A window that must react to other work uses a timer,
  `MsgWaitForMultipleObjects` with a time, or `PeekMessage` and `sleep`.

## 6. Ends

`ForeignError` is a union: `crashed(code)`, `exited(code)`, `deadlinePassed`, `ended`, `callbackEnded(name)`, `callbacksFull(name)`,
`nullPointer(function)`, `outOfRange(function)`, `tooLarge(function)`, `textHoldsZero`, `pointerOfAnother(function)`, `protocolBroken`. `open` throws `ForeignOpenError`: `libraryNotFound(name, reason)`,
`symbolNotFound(name)`, `workerNotStarted(reason)`. Every function that the program can reach is looked up in `open`, so a missing one fails there and not in the middle of a run.

- **A crash:** the waiting call throws `crashed` with the system's code. Every later call throws `ended`. `close()` still ends the value.
- **`exit()` in C:** the same, as `exited(code)`. The program's exit code is not touched.
- **Never started again by itself.** The library's state and every pointer died with the process, and going on silently would be wrong.
  The program opens another.
- **A hang:** `lib.setDeadline(ms)`, none by default. It counts time in C and not in callbacks. When it passes, the worker is killed and the call throws. `lib.ender()` gives a small
  copyable value that crosses to other green threads; its `end()` kills the worker, for a "Cancel" button. A cancelled coroutine's call runs on, as a file operation's does.
- **`close()`** asks the worker to `exit(0)`, so C's buffers are flushed and its `atexit` functions run, waits up to 5 s, then kills it.
- **The program ends first:** Windows: a job that kills on close. Linux and macOS: a small thread in the worker reads a pipe whose other end only the program holds, and calls `_exit`
  at its end. `PR_SET_PDEATHSIG` is not used: it follows the *thread* that forked, and the runtime's threads end.
- **Streams:** the worker inherits the standard streams, so C's `printf` is seen. It ignores Ctrl-C and lives by the program's decision. On macOS, where the program's standard input is its controlling terminal, the worker's is the null device.
- **A library that ends the thread of its call** ends the worker: `exited(code)`. Within a callback, glibc's `pthread_exit` is `protocolBroken` (4.4).

## 7. The worker on each target

**The program's own image, started again in a role.** This exists: a reserved first argument asks for a role, served before `main`
(runtime/startroles.maxon:1-7), and the Linux reaper is one (runtime/linux_reaper.maxon). Nothing extra ships, nothing is written to disk, no second file is signed.

| Target | Start | Loads with |
|---|---|---|
| x64-windows | `CreateProcess` of its own path, only named handles inherited (runtime/subprocess.maxon:58-63 has the list) | `LoadLibraryExW` with the name as written and no flags: Windows' standard search order, as for `LoadLibraryW` |
| arm64-macos | `posix_spawn` of its own path | `dlopen` of libSystem, on the process's main thread |
| x64-linux, arm64-linux | **its own image, through the system's loader**: `/lib64/ld-linux-x86-64.so.2 <image> <marker>`, else musl's | `dlopen` |
| wasm32-wasi | refused, E3104 | |

**Linux.** A Maxon executable is a static `ET_EXEC` with no interpreter (maxon-bin/backend/elf.maxon:1-5), so it has no `dlopen`. But the kernel looks only for
`PT_INTERP`, and a dynamic loader run by hand looks only for `PT_DYNAMIC`. An image with the second and not the first is **static when the user starts it and dynamic when the loader does**.
Prototyped: one file, started directly, reported no libc, then re-executed itself through the loader, called `dlopen`, `cos`, and `qsort` with a C callback. It worked unchanged under
glibc 2.31 (Ubuntu 20.04) and under musl (`ld-musl-x86_64.so.1`); musl takes `libc.so.6` as itself. So there is no second executable and no choice of libc at build time. A program with no foreign type gets no dynamic section and is byte for byte what it is
today. On a system with no loader at all, `open` throws `workerNotStarted` and the rest of the program works. A library must match the system's libc.

**Two traps for the implementer, both read in the code:**
1. The role must branch off **in the entry stub, before the thread's context is set up**. On x64-linux that context is a word at `fs` (maxon-bin/backend/targets.tsv:62), and in the worker
   `fs` is libc's. On Windows the entry registers a vectored exception handler that runs first (maxon-bin/backend/entry.maxon:704-712); in the worker it would take C's and C++'s own exceptions.
2. A callback stub can be entered on a thread that Maxon never saw, so it reads no thread context.

**The stubs** are generated by the compiler for each declared signature, from the host conventions in targets.tsv. Two gaps to fill: Windows' host convention has no float
arguments (targets.tsv:59-60), and no convention classifies a struct passed by value. `callHostN` passes words only and does not exist on Linux (maxon-bin/ast/builtins_raw.tsv:249-263), so it is not the road.

**Callback addresses** come from a fixed table of small stubs in the image, 1024 of them, linked only where a callback is used. Go does the same on Windows, with 2000 and never reused
(`runtime/zcallback_windows.go`, `cb_max`); ours are reused after a release, or when the call that a closure was lent for returns. A table needs no memory that is both writable and executable, which macOS refuses without an entitlement.

**What ships** is the program, and beside it any dynamic library that the system lacks. No C compiler is needed.

### 7.1 Static libraries

A static library is linked into the program's own executable by Maxon's own linker, in a part that only the worker can use. It is isolated exactly as a dynamic library is. No C compiler and no system linker is needed, and cross-compiling works with an archive of the target.

**The main use** is the user's own C beside the legacy library:

```maxon
foreign type Prices has library ["glue/prices_all.lib", "vendor/legacy_prices.lib", "legacydb.dll"]
	foreign function total_of_file(path String) returns CDouble
end 'Prices'
```

`total_of_file` makes the million small calls inside the worker (section 0). The three libraries are one unit: the glue calls the archive beside it, and both call the DLL.

**How a source names it.** There is no syntax of its own. **The written name decides** which kind of library it is, and no static library is searched for:
- A name that ends in `.lib` or `.a` is a static library, read at build time. Its path is relative to the source file that declares the type. A file that is not there is a compile error with the full path.
- Any other name is a dynamic library. The worker gives it to the system's own loader as it is written, so it is found as any program of that system finds one. **The program's own directory is searched on every system**, so a library can ship beside the program. The worker has the current directory and the environment that the program has at `open`.

| System | A plain name is looked for in, in this order | How |
|---|---|---|
| Windows | the program's directory, the system's directories, the current directory, `PATH` | `LoadLibraryExW` with no flags |
| Linux | `LD_LIBRARY_PATH`, the program's directory, the loader's cache, the system's directories | `dlopen`; the image's dynamic section has the `DT_RUNPATH` `$ORIGIN` |
| macOS | `DYLD_LIBRARY_PATH`, the program's directory, the current directory, the system's libraries, `DYLD_FALLBACK_LIBRARY_PATH` | `dlopen("@executable_path/<name>")`, and `dlopen(<name>)` only where that file does not exist |

A name with a directory in it is a path, absolute or from the current directory, and nothing is searched, but that on macOS `dlopen` itself looks first in `DYLD_LIBRARY_PATH` for a file of the path's last name. On macOS a library of the program's directory that exists and does not load is an error: the search does not go on to another copy.
- An import library (`sqlite3.lib` beside `sqlite3.dll`) holds no code. It is refused, and the error names the DLL to write instead.
- Names that differ by target stand under `#if os(...)` and `#if arch(...)`, as for dynamic ones.

**Where the code goes.** Segments of their own in the executable, reached only from the worker's table of functions.
- **The program removes them from its address space before `main`**: `munmap` on Linux and macOS, `PAGE_NOACCESS` on Windows. A stray jump into them then faults, as into any unmapped page. The linker also refuses a reference from the program's part to the foreign part.
- **The system's loader does nothing for this part.** Its absolute addresses, its imports and its constructors are in tables of Maxon's, which the worker applies: bind the names with `GetProcAddress` or `dlsym`, relocate, make text and constants read-only, run the constructors. So no foreign code, not even the `DllMain` of a library it needs, runs in the program's process.
- Nothing more ships than the one executable.

The other places: a shared library made from the archive and written to disk at the start (a second file, virus scanners, signing), or loaded from memory (a loader of Maxon's own on three systems, and memory that is written and then executed, which macOS refuses without an entitlement). They isolate no better.

**The linker.** It reads COFF for x64, ELF for x64 and arm64 and Mach-O for arm64: the formats of the native targets. Each reader gives one common model (sections, symbols, relocations, groups), and one pass selects and lays out.
- **Archives:** the symbol maps of the three systems, long names, and a map made from the members where there is none. A member is taken only when it defines a name still wanted, repeated over all the archives until nothing changes, so their order does not decide whether a name is found. The first archive that defines a name wins. Two strong definitions among the members taken are an error that names both.
- **Sections** are taken only as far as the declared functions reach them.
- **COMDAT and weak:** all COFF selections (none, any, same size, exact match, associative, largest), ELF groups, weak definitions, weak undefined names (zero), COFF weak externals, common symbols.
- **Relocations:**

| Format | Kinds |
|---|---|
| COFF x64 | `ADDR64`, `ADDR32NB`, `REL32`, `REL32_1` to `_5`, `SECREL`, `SECTION` |
| ELF x64 | `64`, `PC32`, `PLT32`, `PC64`, `GOTPCREL`, `GOTPCRELX`, `REX_GOTPCRELX`; thread-local: `TPOFF32`, `GOTTPOFF`, `TLSGD`, `TLSLD`, `DTPOFF32` |
| ELF arm64 | `ABS64`, `PREL32`, `PREL64`, `CALL26`, `JUMP26`, `ADR_PREL_PG_HI21`, `ADD_ABS_LO12_NC`, `LDST8` to `LDST128_ABS_LO12_NC`, `ADR_GOT_PAGE`, `LD64_GOT_LO12_NC`; thread-local: local-exec, initial-exec, `TLSDESC` |
| Mach-O arm64 | `UNSIGNED`, `SUBTRACTOR`, `BRANCH26`, `PAGE21`, `PAGEOFF12`, the `GOT_LOAD` pair, `POINTER_TO_GOT`, the `TLVP_LOAD` pair, `ADDEND` |

- **Constructors:** `.CRT$XI*` and `.CRT$XC*`, `.init_array` and `.ctors`, `__mod_init_func`, run in their order. Destructors and `atexit` run in the worker's `exit(0)`.
- **Unwinding:** the archive's rows join the image's own table: the exception directory on Windows, `.eh_frame` with its header on Linux, `__unwind_info` on macOS. C's `__try` and C++ exceptions then work inside the library. None may cross a callback or a call (4.4).
- **Thread-local storage:** the executable carries the template and the system's loader gives each thread its copy. The program's threads get one too, which is data that no program code uses.
- **C++** is C++ inside and C at its edge. The library's `extern "C"` functions are declared.

**What the archive needs.** A name is looked for in this order:
1. the archives named, in their order;
2. small support routines that compilers expect and no system library has, supplied by Maxon: `__security_cookie` and its checks, `__GSHandlerCheck`, `__chkstk`, `_fltused`, `atexit`, the 128-bit helpers such as `__udivti3`, `__dso_handle`;
3. the system's C library, from a checked-in list of its names: `ucrtbase.dll`, `kernel32.dll` and `ntdll.dll`; libc with its math, thread and loader parts (the names glibc and musl share); libSystem;
4. the dynamic libraries named beside it. The build cannot open one for another system, so these names are looked up in `open`, which throws `symbolNotFound(name)`.

If no dynamic library is named, a name left over is a **compile error**: the name, the member and the archive that want it, and the fix, to name the library that has it. On Windows `ucrtbase.dll` holds even the C++ exception routines (checked here), so C needs no other name there; C++ needs `msvcp140.dll`. On Linux C++ needs `libstdc++.so.6`, on macOS `/usr/lib/libc++.1.dylib`. An archive built for the static C runtime (`/MT`) uses the same names and gets the system's. The `/DEFAULTLIB` wishes of an object are not followed; the error quotes them.

**Refused by name**, each error saying what to change:
- 32-bit absolute addresses (`R_X86_64_32`, `32S`, `ADDR32`), and absolute addresses in code: compile with `-fPIC`;
- data of a dynamic library used directly without the GOT: the same fix;
- objects for link-time optimisation (`/GL`, LLVM bitcode, GCC's LTO): compile without it;
- another system's or processor's objects, universal archives without the target's part, thin archives, linker scripts, .NET objects;
- `IFUNC` symbols, and text over 128 MB on arm64.

An unknown relocation kind is an error with its number, the member and the archive. It is never ignored.

**Learned from:**
- **Go** (`cmd/link/internal/loadpe`, `loadelf`, `loadmacho`, `ld/ar.go`): one common model behind three readers of about 800 to 1,200 lines each; the loop that takes members until nothing changes. It reads four COFF x64 relocation kinds and no thread-local ones, and gives the rest to the system's linker (`ld/config.go`, `mustLinkExternal`). Maxon has no second linker, so it must cover more or refuse.
- **lld:** names an archive offers are kept as lazy symbols, which makes the order of archives matter less. Its COFF and ELF linkers share a design and little code. Maxon shares the selection and layout, since it needs no speed at the scale of a browser and no linker scripts, identical-code folding, LTO or debug information of C.
- **The old compiler** searched four directories for `<name>.lib` and linked statically or loaded a DLL by what it found, and one of its texts put the static code in the program. Here the written name decides, and the code runs in the worker.

**The build.** The archives' bytes are inputs: their digests are in the build record and in the key of the linked part, with the target, the functions wanted and the compiler. The linked part is one cached unit, so an edit of Maxon code does not link C again. An edited archive rebuilds that part and no Maxon module.

## 8. What the safety rests on

**Promised:** no bug in the foreign code can corrupt a Maxon value or end the program. This rests on:
1. separate address spaces;
2. the program **distrusting the shared section**: it reads each word once into its own memory, then checks it. Lengths are bounded by the message, numbers by the callback table, values by their range. No address from the section is ever followed by the program;
3. the worker getting no handle through which a stray write reaches the program. So its replies do not go through the program's completion port, whose packets carry pointers that the program would follow; an event is signalled, and the program ties it to its own port or waits on it.

**Not promised:**
- **It is not a sandbox.** The worker is the same user. Hostile C can read files, use the network, start programs and, on most systems, debug the program itself. Do not load a library you would not run.
- A wrong declaration can make C misbehave. Then the worker crashes or answers nonsense; Maxon's memory stays whole.
- A library can lie: a wrong number in range is a wrong number.

**C linked into the executable changes none of this**: the program unmaps it before `main` and never calls it (7.1).

Restricting rights (seccomp, AppContainer, the macOS sandbox) could be a later clause on this same worker. It is not promised here, and `docs/` must not use the word sandbox for this.

## 9. Tools and other work

- **Build cache:** a foreign type is source like any other. A dynamic library is not an input of the build; a static one is, by its bytes (7.1).
- **Interpreter:** refuses at the call by name, as it does for shared sections and debuggees (`reason` rows, maxon-bin/ir/runtime_entries.tsv:1500-1516). `maxon test` runs natively and is not affected.
- **Debugger:** follows the program. The worker is a process of its own; `lib.workerId()` and an environment variable that has it wait at start let a C debugger attach. The parked thread's wait reads "waits for a foreign call of Libc.qsort".
- **Sanitizer and leak check:** cover Maxon's memory as today. Pointers and kept callbacks are linear, so C-side leaks are compile errors as far as the declaration tells them.
- **Test tooling:** a program's process tree gains the worker, which the runners' job or group already covers. Tests use libraries that every system has; no C toolchain in the gate.
- **#36 (packages):** the package's marker says that the package declares foreign types, and a program that uses such a package without allowing it is refused, naming the package. That is Vale's whitelist, reduced to one line. It waits for #36's stage 2, which has no marker yet.
- **#993 (stacks that move):** independent. No C frame and no address of a Maxon frame crosses. A callback runs on the green thread's own stack, which grows as for any call.
- **#612 (static-PIE on Linux):** meets this in elf.maxon. When the loader maps the image it applies the relocations, and the image's own start must then not apply them again. Position-independent code is what 7.1 asks of archives, so they fit it.
- **The scheduler:** this design needs only two things of it: the bracket of a blocking call (`enterBlocking`) and an event that ends a wait. A change to when senders are slowed does not touch it.
- **#350 (native plugins)** stays separate: it loads *Maxon* code in the process, whose safety the compiler proves.
- **`SharedMemory` and `Process`:** the runtime's own section, start and wait code is used, not the public types. `SharedSegment` is named, and another process could take the name; the worker's section is unnamed and inherited.

### 9.1 The tool for declarations: `maxon safeffi`

A wrong declaration cannot harm the program, but it makes C crash or answer nonsense. The tool compares declarations with the library and its header, and writes them from a header. It is written in Maxon, reads files only, needs no C compiler and never runs the library.

```text
maxon safeffi check [<file|dir|target>] [--library=<file>]... [--header=<file.h>]... [--include=<dir>]... [--define=<name>=<value>]... [--safeffi-define=<name>[=<value>]]... [--target=<arch>-<os>] [--json]
maxon safeffi generate (<header.h>|--metadata=<file.winmd>) --library=<file> --type=<Name> --output=<file.maxon> [--only=<pattern>]... [--add=<pattern>]... [--tests] [--include=...] [--define=...] [--safeffi-define=...] [--target=...]
```

Two words after one command is the form of `profile run` and `cache trim`. Both exit 1 when something is wrong.

`--define=` sets a constant of the Maxon program, as in every other command. `--safeffi-define=` sets a macro for the C header.

#### Check

**The library:** every declared function is in it. Where one is not, the error gives up to three nearest names (edit distance, and the known near misses: `MessageBox` for `MessageBoxW`, a leading underscore, `@8` decoration). A C++ name is reported as one: it needs `extern "C"`.
- Read: PE export tables, ELF dynamic symbols, Mach-O symbol tables and export tries, `.tbd` text files, and the symbols of archives in the three formats.
- Which file: a static library is found by the declaration. A dynamic one is looked for beside the source and, on the host's own target, where the worker would find it. `--library=` names it otherwise. A library that is not at hand is reported as not checked, and the exit code is 1; it never passes silently. macOS keeps its system libraries in no file, so those need the SDK's `.tbd`.

**With a header:** number and types of parameters, the result, and the size and offsets of structs agree with it. A declaration agrees when it is **one valid reading** of the C type: `int *` may be `mutates CInt`, `sets CInt` or `mutates` an array. A `const` parameter declared `mutates`, a width, a sign or a missing field does not. Where the header alone cannot settle it, the answer is **not decided**, with the reason, and never a guess in either direction.

**A build does not run the check of a dynamic library by itself**, even when the file is at hand. The result would depend on what happens to be on the machine and not on the program: the same source would build on one machine and fail on another, and mostly not when cross-compiling. `open` finds a missing function at run time, and a CI job runs `maxon safeffi check --target=...` with the target's files. **A static library is always checked**, for every target, since the link must read it (7.1).

#### Generate

It writes one file: the `foreign type` with its functions, the records, enums, constants (`#define` with a constant value) and callback types that they use. Only functions the library has are written; `--only=` narrows them further. The output is formatted and has no time stamp or path, so it is the same on every host.

**What a header does not say** is marked by **a type name that nothing declares**. The compiler refuses it with the error it has for any unknown type (E3011), at each place, all of them in one run. No diagnostic or syntax is added:

```maxon
	// int read_all(reader *r, uint8_t *buffer, size_t n);  buffer: one or many? filled, read or both? may it be null?
	foreign function read_all(r Reader, buffer DecidePointer, n CSize) returns CInt

	// char *title_of(reader *r);  who frees it? may it be null?
	foreign function title_of(r Reader) returns DecideOwner
```

An agent settles each one from the library's documentation, by writing the real type and convention in its place. `DecidePointer`, `DecideOwner`, `DecideCallback` (for one call, or kept?) and `DecideType` (`void *`) are all the marks.

**A mark stands where a wrong guess would run and be wrong.** Where a wrong guess ends in an error, the strict reading is written and nothing is marked. `generate` prints every such reading, with its function and parameter, as the list of what it assumed:

| In C | Written |
|---|---|
| `T *`, `const T *` of a scalar or a record; `T **` | `DecidePointer` |
| `void *` | `DecideType` |
| a returned pointer to memory: `char *`, a record | `DecideOwner` |
| a function pointer | `DecideCallback` |
| `const char *` lent, or returned | `String`; null throws, and the comment says so |
| a pointer to a type the header never defines, lent | its `foreign pointer`, lent. If the function ends it, nothing else can end the value, and E3919 asks |
| the same, returned | `DecideOwner`: it may belong to another object |

**What a header does say is used:** Microsoft's annotations (`_In_`, `_Out_`, `_Inout_`, `_In_opt_`, `_Out_writes_`), `_Nullable`, `_Nonnull`, `static 4` in an array parameter, `const`. Such a parameter gets its real type.

**Ranges.** A header does not know a range, so the C names are written (`CInt`). The printed list of assumptions ends with one line that invites the author to give a number with a meaning a typealias of its own, `typealias Volume = int(0 to 100) implements CInt`. It marks nothing in the file, since a C name is correct as it stands, and `check` accepts the alias as a valid reading.

#### The C reader

- **The whole preprocessor** of C11: includes, conditions, both kinds of macros, `#pragma once` and `pack`.
- **Declarations only:** typedefs, structs, unions, enums, prototypes, and constant expressions with `sizeof`. Bodies of inline functions are skipped by their braces. `__declspec`, `__attribute__`, calling conventions and `__asm__` names are understood or skipped by a list.
- **The target's view:** predefined macros and widths are those of the target's usual compiler (MSVC; GCC on Linux; clang on macOS). `CLong` follows.
- **Headers of the C standard library** come with Maxon, written for this purpose: their types and constants, no functions beyond the common ones. So a library's header can be read on a machine with no C installed. **One reading uses one C library:** Maxon's own headers, unless a folder of `--include=` holds the target's C library; then that one is used whole, and never a mixture. Any other header that is missing is an error with the name and `--include=`.
- **Refused by name:** C++ (`class`, `template` or `namespace` outside `#ifdef __cplusplus`), K&R definitions. An unknown extension is an error with its place, never skipped by guessing.
- **Left out and listed**, in the output's head and on standard output, each with its reason: variadic functions, functions with unions, bit fields, packed records, `long double`, `_Complex` or vector types, inline functions, macros with parameters. The user's own C covers them (section 0).

#### Windows' own functions

The source is Microsoft's published metadata (`Windows.Win32.winmd`, MIT licence, from a NuGet package that the user downloads). It gives direction, optional parameters, the parameter that holds an array's length, the DLL of each function, typed handles, and how a handle is freed. So nearly nothing is left to decide. `windows.h` would need most of Microsoft's extensions instead.

**It is worth its own task**, after the generator: Windows' functions are the likeliest thing to be called at all, the reader is a small one (tables of a documented format), and it shares nothing with the C reader but the writer of the output. The file is not shipped with Maxon.

#### Tests

`--tests` writes two files beside the declarations. They are apart because a file that does not compile stops only its own run (checked here: `maxon test sqlite.maxtest` passes while the other file is open).

**1. `<name>.maxtest`, complete.** It fails only for a real fault.
- The library opens, `missingFunctions()` is empty, it closes. That supplied method looks up every declared function, not only those the program reaches.
- **Sizes and offsets, only against the library's own debug information** (PDB or `.debug$T`; DWARF). The numbers are written into the test and compared with the layout that the call stubs use. That is independent: the library's compiler laid the record out.
- Where there is no debug information, no layout test is written, and the output says so. Numbers that Maxon computes from the same header are no evidence, since both sides would share one misreading.
- The metadata's stated sizes and packing count as evidence too: they are Microsoft's and not ours.

**2. `<name>_calls.maxtest`, open.** One test for each function, with the call written and everything that is not known left as **a name that nothing declares**. It is E2004, the value's counterpart of the marks above:

```maxon
test 'atoi gives what its documentation says'
	var c = try Libc.open() otherwise panic("the library does not open")
	let result = try c.atoi(decideText) otherwise panic("the call failed")
	c.close()
	if result != decideResult then panic("atoi gave {result}")
end 'atoi gives what its documentation says'
```

An agent fills it in from the documentation or the library's C examples, or deletes it. **The generator never invents an argument and never calls a function to see what it does:** the worker has the user's rights, and C can delete files there.

#### A second run

**Nothing that exists is ever rewritten.** If the output file exists, `generate` changes nothing: it reports what `check` finds, lists the header's functions that are not declared, and exits 1. `--add=<pattern>` writes those that match, with their types, at the end of the type, and their open tests at the end of the test file. A declaration that someone settled agrees with the header as one valid reading, so it is not reported again. To have one written afresh, delete it and add it. A layout number that a new version of the library changes fails its test, which is its purpose.

#### How it is tested, with nothing installed

- **Readers:** small libraries of every format and target are checked in, each with its C source beside it. The readers only read files, so every host runs all of them. Static linking (7.1) uses the same files. 2,000 damaged copies must each end in an error.
- **C reader:** headers written for the tests, one for each construct and refusal, and the exact output for each. For layouts, the expected numbers come from C compilers (cl, gcc and clang) that were run once, and are checked in.
- **Metadata:** a small `.winmd` checked in.
- Whole headers of real libraries are read by hand before landing and named in the report. They are no part of the gate.

**Learned from:**
- **Rust's bindgen** writes raw pointers and leaves direction and ownership to a wrapper; here the file does not compile until they are settled. It needs libclang on every machine that builds. Its layout tests compare Rust's layout with clang's reading of the header; with no clang here, only the library's own debug information is a second opinion. It skips inline functions, as here.
- **Go's cgo** asks the C compiler for its DWARF to learn the types: the same evidence, but at every build and with a compiler. Its `debug/dwarf`, `debug/pe`, `debug/elf` and `debug/macho` show the readers' size.
- **The old compiler** planned a `maxon bindgen` and never had it.

## 10. The cost, measured

Two processes on this machine (Ryzen 7 5800X, Windows 11), C at -O2, shared section, events; 5 s of runs. The machine ran other work too. A single call's timer has a step of 100 ns; the callback row is an average over 5000 and is the finer one.

| | median | p99 |
|---|---|---|
| a call inside one process, for comparison | 0.0014 us | |
| **callback inside a running call, 20 us of spin** (the design) | **0.1 us** | 0.12 us |
| **call, no spin** (the design) | **8.5 us** | 20 us |
| callback with no spin | 11 us | 14 us |
| start of a worker to its first reply | 13.5 ms | 15 ms |
| copy of 64 KiB / 8 MiB into the section (in cache) | 0.6 us / 92 us | |
| qsort of 10,000 ints, 158,458 callbacks | 10.7 ms, against 0.7 ms in one process | |

As built, a callback is about 0.3 us there and back on Windows and 1.3 us on Linux, a system call included, where C calls
again at once. After 20 us without a message each side sleeps, and the next call or answer then costs about 10 us on Windows.
A `qsort` of 10,000 numbers takes about 40 ms on Windows and 150 ms on Linux.

Marshalling, the runtime's blocking bracket and validation are not in these figures. Reading them:
- A call costs about 10 us. For a call that does a millisecond of work that is 1 %.
- It is wrong for a small function called in a loop. C of the user's own makes that loop one call (section 0).
- **Large data:** a lent array is copied once, into the section, and C reads it there. `mutates` copies twice.
- Arrays of signed C integers are stored at 8 bytes an element (LANGUAGE_REFERENCE.md:720, "Storage"), so they are converted and not just copied.

## 11. Refused, with reasons

| Option | Why not |
|---|---|
| **C in the process, as cgo and Rust do** | One wild write corrupts the program, which #995 rules out. Go also needs a stack switch, pinning and rules on what pointers C may keep (`runtime/cgocall.go`), and Maxon would add moving stacks |
| **An in-process mode** | Maxon is a safe language. One such mode, used where a call is slow, would make the promise depend on every dependency |
| **Requests that hold many calls, spinning on every call, buffers mapped in both processes** | They only make small calls or copies faster. One large call in C does more |
| **Building with the system's linker** | A toolchain to install, and no cross-compiling |
| **Searching directories for a static library** | What a search finds would decide silently between two kinds of library |
| **A build that checks a dynamic library when it finds the file** | The same program would build on one machine and fail on another |
| **A generator that guesses, or marks its doubts in comments** | A guess is silent, and nothing makes anyone read a comment |
| **Vale's scrambled references and second stack** | They catch accidents inside one process. Separate processes do more, and Vale's own article calls its version a prototype |
| **Compiling C to WebAssembly** | Memory-safe and fast to call, but no system library, window or driver can be compiled so |
| **Managed resources in the standard library** | Only the library could wrap C, and each system needs its own backend: the reason this was reopened |
| **One hidden worker for the program** | It is mutable state shared by everything, which Maxon has nowhere else. Nobody could say when it starts, ends or recovers |
| **A foreign library as a `service`** | A service's message may not wait, and a callback would be a message to the service that is still in the call: a deadlock by design |
| **Callbacks as messages to a service** | C needs the answer now, and it would come from a service that may be waiting for the same library |
| **A second, small worker executable inside the program** | Must be written to disk on Windows and macOS (virus scanners, signing). On Linux it works from memory, but the loader route needs no second image |
| **Restarting a crashed worker** | Every pointer and all state are gone. It would turn a clear error into wrong answers |
| **Pointer types and `&`** | The four conventions already say address, value, out and in-out |
| **`@extern`, or library names as strings after each function** | The maintainer prefers clauses, and one library is named once |
| **Guessing C widths from ranges** | `int(0 to 100)` could be any of eight C types, and a wrong guess is silent |

**What was learned, by source:**
- **The old compiler**: kept: a worker, started when needed, shared memory, a job on Windows. Changed: a crash ended the program; the worker was hidden; the Linux worker was a `fork`, which is unsafe with threads; no struct, buffer or callback.
- **Go:** the wait is `cgocall`'s; a callback runs on the goroutine that called C (`cgocallbackg`), as here; the fixed table of callback addresses. Departure: the C stack is in another process, so `asmcgocall`'s stack switch has no counterpart.
- **Rust:** `extern` blocks grouped by library; what C keeps must own its captures (`'static`). Departure: Rust's block is `unsafe`; here there is nothing to mark.
- **Vale** (Fearless FFI): copies instead of shared objects, a subprocess as one of its options, the whitelist, linear values.
- **wasmtime:** `Caller`, for section 4.1. This and Vale's FFI are not in the inspirations table and should get a row.

## 12. The tasks

In order; each lands green alone. "Usable" is what a program can do after it.

| # | Task | Areas | After | Usable |
|---|---|---|---|---|
| **T1** (#997) | **Scalars and texts, dynamic, on Windows.** `foreign type`, `foreign function`, `has library`; `open`, `close`, `lastError`; crash and exit as errors; the worker. Other targets refuse by name | `syntax/`, `check/`, `ir/`, `backend/` (host convention, stubs, `entry.maxon`), `runtime/startroles.maxon`, a new `runtime/foreign.maxon`, `stdlib/foreign/` | none | one large call into a DLL, the user's own included |
| **T8** (#998) | **Not planned at present** (on the Backlog): a Windows program with no console window. Not FFI | `backend/pe.maxon`, `driver/`, `projectfile/`, `stdlib/system/build/` | none | |
| **C1** | **`maxon safeffi check`, names.** The command; the readers of names: PE, ELF and Mach-O exports, `.tbd`, the archive container and the symbols of its members; nearest names; the checked-in libraries. **It owns the new `maxon-bin/objects/`**, which S1 to S3 extend with sections and relocations | a new `maxon-bin/objects/`, `driver/`, `commandline/`, CLI documents | T1 | a wrong name found before the program runs |
| **S1** | **Static libraries on Windows.** Contents of COFF x64, the common model, selection and layout; the foreign part of the image, its removal before `main`, the worker's binding; constructors, unwind rows, support routines; the list of system names; the build's inputs. Thread-local storage refused by name | `objects/`, a new selection pass in `backend/`, `linker.maxon`, `pe.maxon`, `driver/cache.tsv`, the build record, the name rule in `check/`, `runtime/foreign.maxon` (start only) | C1 | the user's glue and a legacy `.lib` in one executable |
| **T2** | **Linux and macOS, dynamic.** The dynamic section and the loader route; the macOS start; the pipe that ends an orphan | `elf.maxon`, `macho.maxon`, `entry_linux`, `entry_macos`, `runtime/linux*`, `runtime/macos*` | T1; not beside #612 | T1 on all native targets |
| **T3** | **Records, arrays and pointers.** Section 3: layouts, structs by value on four conventions, `mutates`, `sets`, `consumes`, `foreign pointer`, `Option` | `check/`, `ir/`, the stub generator, `stdlib/foreign/` | T1; may run beside C1, S1, T2 | sqlite |
| **S2** | **Static libraries on Linux**, x64 and arm64: contents of ELF, `.eh_frame` | `objects/`, `elf.maxon` | S1, T2 | |
| **S3** | **Static libraries on macOS**: contents of Mach-O, `__unwind_info`, signing of the new segments | `objects/`, `macho.maxon` | S1, T2; beside S2 | |
| **T4** | **Callbacks.** For one call and kept, nested, the rule of 4.1, fields and `uses`, the spin of a running callback | `check/`, stubs, `runtime/foreign.maxon` | T3 | a sort, a Win32 window |
| **C2** | **The C reader, and `check --header`.** Preprocessor, declarations, layouts, the standard headers | a new `maxon-bin/cheader/`, `driver/` | C1, T3 | a wrong type found before the program runs |
| **T5** | **C's own threads, ends, and memory C keeps.** `serve`, requests from any thread, `setDeadline`, `ender`, `callbackEnded`, `protocolBroken`; blocks and `read` | `runtime/foreign.maxon`, `stdlib/foreign/` | T4 | libraries with threads |
| **G1** | **`maxon safeffi generate`** from a header, `--add`, `--tests` with the open tests and the complete ones without layouts, `missingFunctions()` | a new `maxon-bin/safeffigen/`, `driver/`, `stdlib/foreign/` | C2, T4 | bindings from a header |
| **G2** | **Generate from Windows' metadata** | a new reader in `objects/`, `safeffigen/` | G1 | bindings of Windows' own functions |
| **G3** | **Layouts from debug information**: PDB, `.debug$T`, DWARF; the layout tests, and `check` against them | new readers in `objects/`, `safeffigen/` | G1, S2, S3; beside G2 | |
| **S4** | **Thread-local storage and C++** in static libraries, on every native target | `objects/`, the three image writers | S2, S3 | C++ libraries |
| **T7** | **The test cases of #995.** A window with a pixel buffer on Windows, Linux (X11) and macOS (AppKit, through a small Objective-C file), outside the library; the debugger's variable; figures in `docs/` | `examples/`, `debugger/`, documents | T2, T5; S3 for macOS | |

T1 waits for nothing else. After it, C1 and S1 come before callbacks: the user's own C is a main use.

The marker of #36 is a line in that design, done at its stage 2.

**Evidence for S1 to S4.** No C compiler runs in the gate, so small archives are checked in with their C source beside them, built once by MSVC, clang and GCC. Each task owes: a program for each relocation kind, COMDAT selection and refusal of 7.1; 2,000 damaged archives, each ending in an error and never in a panic; proof that a jump into the foreign part faults in the program; and the same bytes for programs without an archive. C1 to G3 owe what 9.1 says.

**Evidence for the rest.** T4 widens what the compiler accepts (a lent part of a value that is lent `mutates`), which amends the ownership design. Before it lands: the switch with its tests, a hand corpus, one gadget at 2,000 programs an oracle, a
mutation gate for the switch, a verdict diff over the corpus programs it can touch, and a red team at that rule alone. The other tasks need their own cases, among them a hostile worker that writes random bytes into the section (T1, again in T4).

No task but T4 lets the compiler accept a program that an approved design refuses.

**No seed is needed** until the compiler itself uses a foreign type, which it should not.

## 13. The maintainer's rulings

1. **C runs in a worker process, always.** There is no in-process mode, as a rule of the language: Maxon is safe.
2. **The library is a value, opened and closed.** One value is one process, and its owner sees a crash.
3. **The words** are `foreign type X has library "..."`, `foreign function` and `foreign pointer`.
4. **Static and dynamic libraries are both supported**, with the same isolation. The written name tells them apart.
5. **A program must allow each package that calls C.** This comes with #36.
6. **Safe FFI is for legacy libraries, called for large pieces of work.** The cost of a call is accepted. Many small calls are made one by the user's own C.
7. **A tool checks and generates declarations**, and writes tests beside them (9.1).
8. **Its commands are `maxon safeffi check` and `maxon safeffi generate`.**
9. **The generator marks only the places where a wrong guess would run and be wrong**, and prints a list of everything it assumed.
10. **A dynamic library is found the way the system finds it**, since that is what people expect, and in the program's own directory on every system.
11. **WebAssembly gets components, not safe FFI**, as a later project of its own (maxon-lang/maxon#1002).
12. **`foreign` stays on each function, and Maxon methods stay allowed in a foreign type, which is a type and no interface.** The word tells a C function from a method whose body was forgotten.
13. **A number crosses as the C type it names, by `typealias Volume = int(0 to 100) implements CInt`, and never by its range alone**, not even an exact one: `int(0 to 255)` would silently be one byte where C has an `int`, and every later field of a record would be read from the wrong place. Ranged aliases of the program's own are preferred to the bare C names, in fields, elements and what a pointer points at as in parameters.

## 14. Verified, and assumed

**Verified by running:** the figures of section 10; the two starts of one Linux image under glibc 2.31 and musl on x64; with the released compiler 0.7.0, a model of a foreign type in ordinary Maxon: a callback type whose first parameter
is `mutates` the library, a named function and a closure as callbacks, a nested call, state in a field, a linear pointer consumed by a call; and that a callback cannot swap or move the library (E3900, E3919) and a closure cannot capture it (E3102).

**Verified by running, for static libraries** (a linker of about 300 lines in Python, and two C programs that carry its output in their own image):
- **Windows x64:** an archive made by MSVC (`/O2 /MD /GS`), with members taken from `msvcrt.lib`: 6 objects of 4,240. The program made the part inaccessible in 1.3 us. The worker bound 10 names, applied 5 absolute addresses and ran the constructor. Tables of function pointers, `printf`, `malloc`, `qsort` with a callback, a 20 KB frame with a stack check, a jump table and a caught `__try` fault all gave the right answers. The last works only with the archive's unwind rows in the image's exception directory: `RtlAddFunctionTable` does nothing for addresses inside an image.
- **Linux x64, glibc 2.31:** the same C from clang (`-fPIC`), with a weak undefined name. The program unmapped the part in 2 us, a jump into it ended in SIGSEGV, and the worker ran it all.
- **Relocations in Microsoft's own static runtimes** (`libcmt`, `libvcruntime`, `libcpmt`, `libucrt`, 2,144 members): only `ADDR64`, `ADDR32NB`, `REL32`, `REL32_1`, `REL32_4` and `SECREL`.

**Verified for the tool**, with the released compiler 0.7.0: undeclared types are each reported as E3011 in one run; an undeclared value in a test is E2004; the other test file still runs when named.

**Verified by running, for the search on Linux** (x64, glibc 2.31, C programs started through the loader as the worker is): a plain name is not found beside the program without a `DT_RUNPATH`; with `$ORIGIN` it is, by an absolute and by a relative path of the image; `LD_LIBRARY_PATH` comes before it; `./name` is taken from the current directory.

**Read in the code:** every `file:line` above, and Go's linker as named in 7.1.

**Assumed, not verified:**
- for static libraries, not run: macOS, arm64, thread-local storage, C++ exceptions, unwind tables on Linux and macOS, musl, archives by GCC, a glue archive beside a second archive and a DLL. The lists of arm64 and Mach-O relocations are from the formats and not from a survey of archives;
- that macOS lets a signed program unmap a segment of its own image before `main`. If not, `mprotect` to no access does the same work;
- the section of 1 GiB, reserved and committed as needed (T1);
- what the Windows metadata states for each parameter: known from its use by other languages' generators, not read in a file here. G2 starts by reading one. How C libraries in practice fall under the marks of 9.1 was not measured either;
- the programs of section 2.2 and 2.3 follow those of the reference, which were built and run; that of 2.4 was not compiled. The model also showed that a method cannot today pass its `self` to a `mutates` parameter (E2013), so the supplied call must be made by the compiler and not written in the library;
- on macOS: AppKit on the worker's main thread, and library validation in a signed program;
- `$ORIGIN` under musl's loader;
- a shared futex on Linux and a cross-process wait on macOS as cheap as an event on Windows. If macOS has no public one on the oldest version supported, a pipe wakes the sleeper and the spin hides it when hot;
- the round trip of a call in the real runtime, which T1 measures. The 20 us spin of a callback is a starting figure and not a ruling.
