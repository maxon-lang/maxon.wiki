# A Maxon program runs in a browser: the target `wasm32-js`, calls to JavaScript, and events as messages to services

STATUS: draft, waits for the rulings below.

Feature issue: [#1024](https://github.com/maxon-lang/maxon/issues/1024) · Priority: P2

Read against `origin/main` at 8bbad110bc, where `foreign type` (#997) and `foreign pointer` (#1010) have landed for
x64-windows. Line and file names are that commit's.

## Goal

`maxon build counter.maxon --target=wasm32-js` writes `counter.wasm` and `counter.js`. A page that loads `counter.js`
shows a button, and each click changes the text beside it. A service holds the page, and a click is a message to it. All
the code the author wrote is Maxon.

- **Done when:** the program of "The counter" below builds, passes in the gate under Node, and passes in a headless
  Chrome in CI; `docs/` describe the target and what crosses to JavaScript.
- **Not the goal:** `fetch`; bindings for the whole DOM; a UI framework; work on several cores; JavaScript source as
  output; foreign code on `wasm32-wasi` (#1002).
- **Between two designs that both satisfy a stage, take** the one that uses what Maxon has already: safe FFI's calls, and
  the messages that sockets and timers post.

## The order

1. **J1 to J3:** the target, and calls from Maxon to JavaScript. They need no scheduler, and land first.
2. **#824:** services, `async` and `sleep` on WebAssembly. It has a plan of its own; section 5 says what this one needs of it.
3. **J4 and J5:** events, and the counter.

Events wait for services because a service is where Maxon keeps state that changes. Without one, the page's state would
need a second home, with callbacks and a rule for when they may run, and all of it would go once services arrived.

## Why WebAssembly and not JavaScript source

A word of the IR is 64 bits, and a JavaScript number is exact to 53. The IR and `runtime/` work on addresses and
explicit drops, which JavaScript objects do not have. Output as JavaScript source needs a second lowering and a second
runtime. WebAssembly needs neither, and reaches the DOM through the JavaScript functions it imports.

## Rulings needed

A stage takes the recommendation where no ruling was given. **1 and 2 touch what the maintainer decided for safe FFI, so
they need an answer before J3 starts. 5 was ruled by the maintainer on 2026-12-24.**

| # | Question | Recommendation |
|---|---|---|
| 1 | Do `foreign type`, `foreign function` and `foreign pointer` also name JavaScript, on this target alone? | **Yes.** `open`, `close`, the `try` at each call and the ownership rules carry over. Safe FFI's rule 11 gives WebAssembly components instead (#1002); that stays true of `wasm32-wasi`. |
| 2 | Safe FFI never runs C in the program's process. JavaScript runs in the program's own thread. Is that allowed? | **Yes.** The reason for the rule is memory safety. A JavaScript module is given values and handles, and never the program's memory or instance, so it cannot write a Maxon value. A thrown exception becomes an error. An endless loop in it does hang the page. |
| 3 | What numbers cross? Safe FFI refuses a range that names no C type, since C's layout depends on the width. | **Any range within ±(2^53 − 1), and any float.** JavaScript has one number type and no layout, so the range is enough. A wider range is E3934. |
| 4 | Must a `foreign pointer` be ended by hand here, as in C? | **No.** On this target its end is a drop, which gives back its place in the loader's table. JavaScript's collector ends the object. |
| 5 | #824 was moved to the Backlog on 2026-12-21, "until WebAssembly has threads". Does it come forward? | **Yes (ruled 2026-12-24).** #824 is a stage of this feature. Threads would not solve it: a green thread must still be suspended, which WebAssembly threads do not do. One thread is enough for services that take turns. |
| 6 | What may JavaScript hold of the program's? | **A `PostedMessage`, and no function.** A socket and a timer take one already. JavaScript then never runs Maxon code in the middle of other Maxon code. |

## Design

### 1. The target

- `wasm32-js` is the processor `wasm32` on a new system `js`, a row of `maxon-bin/backend/targets.tsv`: `os(Js)`, image
  `wasm`, and a new way to reach the system, `host`, beside `components`.
- **What means "one thread" is asked of the processor, not the system.** About 60 places in `runtime/` say
  `#if os(Wasi)`. Those that mean one thread or no scheduler become `arch(wasm32)`, so that #824 changes them once for both
  systems. What stays under `os(Wasi)` is the host layer, `runtime/wasi.maxon`, and `runtime/js.maxon` stands beside it.
- The `missing` column of `maxon-bin/ir/runtime_entries.tsv` takes the name of a processor too. Its ~380 `wasi` rows
  that both systems lack say `wasm32` once.
- The link stops knowing one host. `wasiImportCount`, `addWasiImports` and `runBody` read the rows of the compiled system in
  `abi.tsv`. The imports of each system stay fixed and in table order, which the function indices depend on.

### 2. The host layer

`runtime/js.maxon` needs these imports, all from one module, `maxon`:

| Import | Browser | Node |
|---|---|---|
| `exit(code)` | ends the program | sets the exit code |
| `write(stream, address, bytes)` | `console.log` and `console.error`, a line at a time | `fs.writeSync` |
| `monotonicNanos()` | `performance.now()` | the same |
| `wallNanos()` | `Date.now()` | the same |
| `entropy(address, bytes)` | `crypto.getRandomValues`, at most 65536 bytes a call | the same |
| `start(address)` | no arguments, no environment | `process.argv` and `process.env` |
| `foreignCall(request)` | section 4 | section 4 |

`sleep` is refused with E3104 until #824: the main thread of a page cannot block.

### 3. The files

- **`counter.wasm`** is the core module, with no component around it. It exports its memory and `start`, and after #824
  `turn` (section 5).
- **`counter.js`** is an ES module that the compiler writes whole, with no tool: a fixed loader, then a table of the foreign
  functions the program can reach (the rows of `g.foreignFunctions`, which the link already makes).
- The loader keeps the memory and the instance in its own scope. It exports `ended`, a promise of the program's exit code.
- It takes a new view of the memory after every call into the program, since a grown memory detaches the old one.
- **What a browser must have:** WebAssembly with bulk memory, and 64-bit integers as `BigInt` between it and JavaScript. That is
  Chrome 91, Firefox 89 and Safari 16.4, of 2021 to 2023, which the vector instructions of [Design-simd](Design-simd) need. A program that drops or clones a type that leads back to itself, such
  as a linked list, needs tail calls too: Chrome 112, Firefox 121, Safari 18.2, the last of December 2024. J2 replaces those
  with a loop on this target, so that every program runs on that set.
- Where WebAssembly is missing or refused, `ended` fails with a message that says so, and the page can show its own. A site
  with a content security policy must allow `'wasm-unsafe-eval'`.
- A panic prints its message, ends the program and leaves the page as it is. The loader enters an ended program no more.

### 4. A call to JavaScript

```maxon
foreign pointer Element

foreign type Page has library "maxon:dom"
	foreign function elementById(id String) returns Option with Element
	foreign function setText(element Element, text String)
end 'Page'
```

- `has library` names an ES module, as `import()` takes it: `"./chart.js"` is beside the loader, and a bare name is the
  bundler's to resolve. The build does not look for it, as it does not look for a DLL.
- The loader imports the modules before it starts the program. `open` then reports a missing module as `libraryNotFound`
  and a missing export as `symbolNotFound`, as for C.
- **The lowering is safe FFI's.** `maxon-bin/ir/foreign.maxon` already writes a request into an area through `rt.foreign.*`.
  `runtime/js_foreign.maxon` defines those entries over an area in the program's own memory, and `foreignCall` hands it to the
  loader. No import is added for each function, so the fixed imports hold.
- The area states the width of every word in it, so it does not change when pointers become 4 bytes (#792).

| Written | What JavaScript gets |
|---|---|
| a number, a `bool` | a number, a boolean. A result outside its range, or not whole, throws `outOfRange` |
| a lent `String` | a string, copied. A result is copied back, a lone surrogate as U+FFFD |
| a lent `ByteArray` | a `Uint8Array`, copied |
| a `foreign pointer` | the object it names |
| `Option with T` | `null` for none. `null` and `undefined` come back as none, and throw `nullPointer` where there is no `Option` |
| `consumes` a `PostedMessage` | a function that posts it (section 6), from J4 on |
| a record, a function, `mutates`, `sets`, another array | refused with E3934 |

- **A foreign pointer is a place in a table of the loader.** One object has one place, with a count, so `==` is
  JavaScript's `===`.
- **An exception never unwinds through the program's frames**, which would skip its drops. The loader catches it, and the
  call throws a new case, `ForeignError.threw(message)`. No release has `ForeignError`, so no release note is owed.
- **No JavaScript module can call into the program.** The loader alone enters it, and never during a call.

`maxon:dom` is a small module inside the loader, written only when a program names it. It is what makes the counter Maxon
alone. J3 gives it `elementById`, `create`, `append`, `setText` and `setAttribute`, and J4 `listen` and `next`. It is not the DOM
binding: that is generated from WebIDL later, over the same mechanism.

### 5. What this plan needs of #824

#824 chooses how a green thread is suspended. This plan asks five things of it:

- **`main` is a green thread that can be suspended.** `await counter.stopped()` in `main` must give the page its thread back.
- **The scheduler returns to its host when nothing can run**, and does not block in a poll. The host enters again by `turn`,
  when a message was posted or the next timer is due. On `wasm32-wasi` the host's side is a loop over `poll`.
- **A turn has a bound.** After about 8 ms with work left, it returns and asks for the next, so that the page can draw. One
  message that computes for long still holds the page: nothing preempts it.
- **A message that JavaScript holds keeps the program alive**, as an armed timer does. With none held, no timer set and nothing
  to run, the program is deadlocked and says so.
- **Frames move with the green thread.** The backend has a shadow stack with its pointer in a global
  (`wasm_emit.maxon`), which the note on #824 names as the first step. One such stack for each green thread is what remains of it.

### 6. An event is a message

- `page.listen(button, event: "click")` gives a `Listener`, a foreign pointer. `page.next(listener, message)` hands it a
  `PostedMessage`, which is posted once, when an event is there. The handler arms it again, as it does a socket's
  `notifyReadable`.
- **No event is lost between two arms.** The listener keeps what comes meanwhile, and `next` posts at once where one waits.
- JavaScript is given a function that posts. It puts the message in the loader's queue, and the loader enters the program by
  `turn` when its thread is free. The first call posts, and later ones do nothing.
- `close()` cancels the messages that the value's library holds.
- **What must be decided while the event is handled is said beforehand**, since the message runs after JavaScript has gone on:
  `listen` takes whether to call `preventDefault`. A choice that depends on the event needs a small JavaScript module.
- What the event holds, such as a key, is not in J4. It comes with the DOM bindings, as an object that the handler takes from
  the listener.

### The counter

```maxon
typealias Clicks = int(0 to 1000000)

foreign pointer Element
foreign pointer Listener

foreign type Page has library "maxon:dom"
	foreign function elementById(id String) returns Option with Element
	foreign function setText(element Element, text String)
	foreign function listen(element Element, event String, preventsDefault bool) returns Listener
	foreign function next(listener Listener, consumes message PostedMessage)
end 'Page'

service Counter implements Ends has stopPolicy Drain
	var page as Page
	let shown as Element
	let button as Listener
	var clicks as Clicks

	static function create(consumes page Page, consumes shown Element, consumes button Listener) returns Self
		return Self{page: page, shown: shown, button: button, clicks: 0}
	end 'create'

	export function start(mutates self)
		self.awaitClick()
	end 'start'

	export function clicked(mutates self)
		self.clicks = try self.clicks + 1 otherwise self.clicks
		try self.page.setText(self.shown, text: "{self.clicks}") otherwise ignore
		self.awaitClick()
	end 'clicked'

	function awaitClick(mutates self)
		try self.page.next(self.button, message: self.handle.post(Counter.Message.clicked)) otherwise ignore
	end 'awaitClick'

	function finish(consumes self)
		self.page.close()
	end 'finish'
end 'Counter'
```

`main` opens the page, finds the two elements, spawns the service, sends `start` and awaits `counter.stopped()`. No compiler
accepts this yet, so its details may change: what becomes of the message when `next` throws is J4's to settle. J5 lands it as
`examples/web-counter/`.

## Stage order

| Done | Stage | Rule it establishes | Waits on | Not beside | Needs a ruling |
|---|---|---|---|---|---|
| [ ] | J1 | What one thread lacks is asked of `wasm32`, what the host lacks of the system, and the link reads its host from the table. No output changes | | #792, runtime-entries | |
| [ ] | J2 | A program that calls no JavaScript runs from `counter.js` in Node and in a page | J1 | #792 | |
| [ ] | J3 | A program calls JavaScript with numbers, texts, bytes and handles, and an exception is an error | J2 | #1011, #1012 | 1, 2, 3, 4 |
| [ ] | J4 | An event is a message to a service, and JavaScript never runs Maxon code in the middle of other Maxon code | J3, #824 | | 6 |
| [ ] | J5 | The counter works in Node and in Chrome, with its costs written down | J4 | | |

**The plan lands in two parts:** J1 to J3, then J4 and J5 after #824. The first part does not wait for the second. After it a
program can compute, print and fill a page once, and cannot react to anything.

## Stages

- **J1.** Section 1 without the new row. Shown by: the same bytes for every corpus program on `wasm32-wasi` before and after,
  and `maxon check runtime` on every target.
- **J2.** The row `js`; `runtime/js.maxon`; the loader, kept as a `.js` source and embedded by a generator; a `node` runner
  beside `wasmtime` in `maxon-bin/driver/targets.maxon`, pinned by `fetch-vendor.sh` as `wasmtime` is. Shown by: the corpus on
  `wasm32-js`, where a case unsupported on `wasm32-wasi` is unsupported here for the same reason, and `sleep` besides; a panic
  with exit code 2; a memory that grows between two writes; every module valid with tail calls off, and a list of 1,000,000
  nodes dropped in constant stack.
- **J3.** Section 4, and `docs/` for the target. The check of what crosses gets a second table, chosen by the target, in
  `maxon-bin/ast/foreigncrossing.maxon`. `refusesForeignTarget` lets the target through. Shown by: each row of the table both
  ways; each limit of a range; text with a zero, an emoji and a lone surrogate; an exception; a missing module and a missing
  export; a handle dropped 100,000 times with an empty table after it; a page filled once by `maxon:dom`.
- **#824.** Its own plan, for both systems. Its cases lose their `unsupported` marker on both.
- **J4.** Section 6. `PostedMessage` crosses, on this target alone. Shown by: 1,000 events in order, some between two arms; an
  event during a call; an event after the service stopped, and after the program ended; `close` with a message held; a
  JavaScript module that calls its function twice; a program that waits for a click and is not deadlocked, and one that
  waits for nothing and is.
- **J5.** The example, a Chrome step in CI's `wasm` part, and the rest of `docs/`. Measured and written in `docs/benchmarks.md`:
  the time of a call with no argument, with a short text, and from a click to the changed text; the size of the files, before
  and after #824.

## Evidence

**Run for this plan:**

- **The core module runs with no component** (Node 22.14, the installed compiler). A script took it out of the `wasm32-wasi`
  component and gave it 12 JavaScript functions in place of WASI's, in about 50 lines. Both programs gave the right output
  and exit code 0.

  | Program | Core module | gzip | Component |
  |---|---|---|---|
  | `hello` | 67,841 bytes | 33,059 | 70,218 |
  | `spectral-norm` | 111,463 bytes | 51,728 | 113,840 |

  `spectral-norm` took 14.5 s under Node at its default size. It was not compared with native or with wasmtime.
- **The shape of the counter works natively** (x64-windows, the installed compiler, in its older spelling of a stop). An ordinary
  type stood for the page and a timer for the browser. The service held the page, armed a message, armed it again in the
  handler three times, and closed the page in `finish`.
- **Neither program of the table needs tail calls:** `wasm-tools validate` accepts both with that feature off. Both use bulk
  memory, and neither uses SIMD. In the compiler, `stepTailSymbol` (`wasm_routines.maxon`) alone writes a tail call.

**Read in the code:** the fixed imports and `runBody` (`wasm_link.maxon`), the foreign lowering (`ir/foreign.maxon`), the
missing entries, the `os(Wasi)` places, the shadow stack.

**Assumed, not verified:** that the `rt.foreign.*` entries fit an area in the program's own memory unchanged (J3 starts by
finding out); that Chrome is on the CI runner; the cost of a call; the 8 ms of a turn, a starting figure; the browser versions in
section 3. Nothing was run in a browser.

## Risks

- **#824 is the largest piece, and the counter waits for it.** Resumable functions make the code larger and slower, by how much
  is not known. Its plan should measure both on `hello` and `spectral-norm` before it chooses.
- **Size.** 33 KB compressed for `hello` is fine for an application and much for a widget. What of the runtime `hello`
  carries was not looked at. The scheduler adds to it for programs that use it.
- **A browser without WebAssembly runs nothing of the program.** Some locked-down settings turn it off, such as Lockdown Mode
  on Apple's systems. There is no fallback in this plan.
- **Two sets of crossing rules under one word.** If ruling 1 goes the other way, J3 needs syntax of its own; the other
  sections stand.

## After this plan

1. `fetch`, as a socket's completions are, and what an event holds.
2. DOM bindings generated from WebIDL.
3. A UI library that sends its changes to the page in batches.
4. A development server that rebuilds and reloads, and source positions in the browser's debugger.
5. Work on several cores, by Web Workers over shared memory.
