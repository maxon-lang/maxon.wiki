# A service declares how it ends, and who stops it waits for the end

STATUS: APPROVED 2026-12-23
Issue: maxon-lang/maxon#785

## Decided

The first option of each choice, and both readings:

- **D1a** A stop runs the messages still waiting, or drops them, as the service declares. **Its spelling, amended 2026-12-24:** a clause of the declaration, `has stopPolicy Drain` or `has stopPolicy Discard`, on its line or below it as the formatter decides (one line to the compiler, with a blank line after the last clause where it is broken), naming a type of the library's `services` module with the interface `StopPolicy` (maxon-lang/maxon#968). Below, `drains` and `discards` after the name are the spelling before that. A policy that a program writes itself, which decides for each message, is maxon-lang/maxon#969. The policy is of the declaration and not of a `spawn`: chosen at `spawn`, every await would need `serviceStopped` handled and every message with an undroppable value an unrun body, also where all instances drain. `@policy` becomes the clause `has backlogPolicy`, and `OverloadPolicy` becomes `BacklogPolicy`.
- **D2a** A service that says neither is a compile error.
- **D3a** `stop()` stops the service and returns once it has ended.
- **D4a** A message that takes something that must be closed says in a second body, `unrun`, what happens when it is dropped.
- **D5a** `stop()` waits as long as the service takes, also for ever. A program that wants to leave anyway ends the process.
- **Reading 1** Only the owner's `stop()` waits. Everyone else calls `requestStop()`.
- **Reading 2** A `stop()` inside a message does not pause the message; its service has not ended until the one it stopped has.

# Part 1: the choices

The recommended option of each stands first and is the one decided. `// new` marks new syntax.

## D1. How does a service declare its end?

**1a. A word after the name: `drains` (finish the waiting messages) or `discards` (clean up and exit).** Recommended: it stands on the service's first line, and only one of the two can be written.
```maxon
service Log drains          // new
	static function create() returns Self
		return Self{}
	end 'create'
	export function write(line String)
		print("{line}\n")
	end 'write'
end 'Log'

function main() returns ExitCode
	let log = spawn Log.create()
	try log.write("hello") otherwise panic("Log has stopped")
	log.stop()               // new, see D3
	return 0
end 'main'
```

This always prints `hello`. With `discards` it may print nothing.

**1b. A library interface, `Drains` or `Discards`.** No new grammar, but a type can list both, so that needs an error of its own.
```maxon
service Log implements Drains          // new
	static function create() returns Self
		return Self{}
	end 'create'
	export function write(line String)
		print("{line}\n")
	end 'write'
end 'Log'

function main() returns ExitCode
	let log = spawn Log.create()
	try log.write("hello") otherwise panic("Log has stopped")
	log.stop()
	return 0
end 'main'
```

## D2. What if a service does not say?

**2a. It is refused, naming both choices.** Recommended: no waiting work is ever lost without someone deciding it. `maxon fix --choices` writes `drains`, which is what every service we ship does today.
```maxon
service Log          // refused
	static function create() returns Self
		return Self{}
	end 'create'
	export function write(line String)
		print("{line}\n")
	end 'write'
end 'Log'

function main() returns ExitCode
	let log = spawn Log.create()
	try log.write("hello") otherwise panic("Log has stopped")
	log.stop()
	return 0
end 'main'
```

```text
error: the service 'Log' does not say what a stop does with the messages still waiting:
write 'service Log drains' to run them first, or 'service Log discards' to drop them
```

**2b. It means `drains`.** The same program compiles and prints `hello`. Less to write, but the end is then not explicit, which the ruling asks for.

## D3. How does one stop a service, and where is the wait?

**3a. `stop()` stops the service and waits on that line.** Recommended: the wait is where the reader sees it.
```maxon
service Log drains
	static function create() returns Self
		return Self{}
	end 'create'
	export function write(line String)
		print("{line}\n")
	end 'write'
end 'Log'

function main() returns ExitCode
	let log = spawn Log.create()
	try log.write("hello") otherwise panic("Log has stopped")
	log.stop()          // new: returns once Log has ended
	return 0
end 'main'
```

**3b. `stop()` returns at once, and the function waits before it returns.** Other work can go on meanwhile, but the wait is invisible.
```maxon
service Log drains
	static function create() returns Self
		return Self{}
	end 'create'
	export function write(line String)
		print("{line}\n")
	end 'write'
end 'Log'

function main() returns ExitCode
	let log = spawn Log.create()
	try log.write("hello") otherwise panic("Log has stopped")
	log.stop()          // new: returns at once
	return 0            // waits here, and on every other way out
end 'main'
```

**3c. The wait is written, and refused if missing.** Nothing is hidden, but every stop takes two lines.
```maxon
service Log drains
	static function create() returns Self
		return Self{}
	end 'create'
	export function write(line String)
		print("{line}\n")
	end 'write'
end 'Log'

function main() returns ExitCode
	let log = spawn Log.create()
	try log.write("hello") otherwise panic("Log has stopped")
	log.stop()          // new: returns at once
	log.wait()          // an error if left out
	return 0
end 'main'
```

In all three, `shutdown()`, `stopNow()`, `self.stop()` and `self.stopNow()` go. With 3a `wait()` goes too; `await log.stopped()` still waits for an end that someone else asked for.

**Reading 1: only the owner's stop waits.** Whoever holds a mere handle, or the service itself, asks with `log.requestStop()` (new) and goes on. The owner must still call `stop()`, and that waits.

**Reading 2: inside a message, the service waits, not the message.** If a message could wait, two services could block each other for ever. So `child.stop()` in a message goes on at once, and the service it belongs to does not count as ended until the child has. The next line of that message cannot rely on the child having ended.

## D4. A dropped message holds something that must be closed. Who closes it?

Here `write` takes an open network connection. If `Log` drops the message, the connection must still be closed.

**4a. The message says it, in a second body that runs instead of the first.** Recommended: the clean-up stands beside the parameter it is for. It is required only where a parameter must be closed, and `maxon fix` writes it where there is one way to close it.
```maxon
service Log discards
	static function create() returns Self
		return Self{}
	end 'create'
	export function write(consumes out TcpClient)
		var peer = out
		_ = try peer.send("hello") otherwise 0
		try peer.close() otherwise ignore
	end 'write' unrun 'dropped'          // new
		try out.close() otherwise ignore
	end 'dropped'
end 'Log'

function main() returns ExitCode
	let log = spawn Log.create()
	let out = try TcpClient.connect("127.0.0.1", port: 8080) otherwise panic("cannot connect")
	try log.write(out) otherwise panic("Log has stopped")
	log.stop()
	return 0
end 'main'
```

**4b. One function for the whole service.** One place, but it has to name every message.
```maxon
service Log discards
	static function create() returns Self
		return Self{}
	end 'create'
	export function write(consumes out TcpClient)
		var peer = out
		_ = try peer.send("hello") otherwise 0
		try peer.close() otherwise ignore
	end 'write'
	function unrun(consumes message Log.Message)          // new
		match consumes message 'which'
			write(out) then try out.close() otherwise ignore
		end 'which'
	end 'unrun'
end 'Log'

function main() returns ExitCode
	let log = spawn Log.create()
	let out = try TcpClient.connect("127.0.0.1", port: 8080) otherwise panic("cannot connect")
	try log.write(out) otherwise panic("Log has stopped")
	log.stop()
	return 0
end 'main'
```

**4c. The compiler closes it.** Nothing to write, but a failed close is hidden, and a value with several ways to end has no answer.
```maxon
service Log discards
	static function create() returns Self
		return Self{}
	end 'create'
	export function write(consumes out TcpClient)
		var peer = out
		_ = try peer.send("hello") otherwise 0
		try peer.close() otherwise ignore
	end 'write'
end 'Log'

function main() returns ExitCode
	let log = spawn Log.create()
	let out = try TcpClient.connect("127.0.0.1", port: 8080) otherwise panic("cannot connect")
	try log.write(out) otherwise panic("Log has stopped")
	log.stop()
	return 0
end 'main'
```


## D5. A service that never ends, for example one blocked reading the keyboard

**5a. No new syntax: `stop()` waits as long as the read does.** Recommended: an exception would bring back the lost work this rule removes. A program that wants to leave anyway ends the process.
```maxon
service Log drains
	static function create() returns Self
		return Self{}
	end 'create'
	export function write(line String)
		print("{line}\n")
	end 'write'
end 'Log'

function main() returns ExitCode
	let log = spawn Log.create()
	try log.write("hello") otherwise panic("Log has stopped")
	Process.exit(0)          // instead of log.stop() and return 0
end 'main'
```

**5b. A third word, `abandons`.** `stop()` does not wait, and the process cuts the service off. This is an exception to the ruling.
```maxon
service Log abandons          // new
	static function create() returns Self
		return Self{}
	end 'create'
	export function write(line String)
		print("{line}\n")
	end 'write'
end 'Log'

function main() returns ExitCode
	let log = spawn Log.create()
	try log.write("hello") otherwise panic("Log has stopped")
	log.stop()
	return 0
end 'main'
```

## What programs will notice

- `_ = spawn W.f()` in `main` now waits, on that line, until the service has ended. If the service needs `main` to act next, the program hangs.
- A service whose message never returns makes `stop()` hang. Today its work is silently cut off instead.
- A service stopped both ways today must choose one. About a dozen test services do this, by a script's estimate, and none that we ship.

# Part 2: the mechanism

"Read" marks what was checked in the source, "survey" what surveys reported.

## The structural cause

The end of a service is decided at each stop, by a pair of names per door: owner, handle, interface handle, self, one-shot. The wait is a second decision that only a suggestion covers. The plan makes each decision once: the declaration says what an end does, read by one predicate and one lowering function that every door uses, and the owner's `stop()` is the one end of an owner and holds the wait.

## The rule, and what "scope" means

- **The check is E3919, which exists.** An owner is linear: every path out of its scope ends it, moves it on or returns it, on `return`, `throw`, `break`, `continue` and a failing `try` (`docs/SUBSET.md`, "The owner of a service", read). After this change `stop()` is the only thing that ends an owner. No new flow analysis is needed.
- **The stopping scope is the call of `stop()` itself.** It returns after the service has ended, so no block or function that contains it can return first. Function or block makes no difference.
- **In a task** (`main`, a test, their coroutines and parallel loops), `stop()` closes the mailbox, then waits.
- **In a service's code** (message, factory, `finish`, unrun body, and their coroutines and loops), `stop()` makes the running service the parent and returns. The parent completes only after the child.
- **The runtime tells the two apart, at the stop.** `serviceAdopt` already asks which service the code works for and returns at once in a task (`runtime/servicetable.maxon:323-333`, read). It now answers whether a service took the child; the compiled code waits where none did. A helper that both a task and a message call is right for each, also across modules.
- **So `runsHeld` goes** (`maxon-bin/check/owners.maxon:77-89`, read), with the two kinds of written ends, the `shutdownThroughHandle` fix and the rewrite-only findings. It walks one module only.
- **E3221 does not change.** `stop()` waits on no party in held code, so it is a call that may park, not a party wait. Programs that `wait()` in a message stay refused until they say `stop()`, which does not wait there. This is no amendment of the held-wait design (#747, #749); the interpreter's held-wait oracle must show it.

**Why `main` cannot return with a live service.** Every spawn gives an owner or is a one-shot. An owner in a task ends by `stop()`, which waits. An owner in a service's state is ended in `finish`, which adopts. An owner never crosses to another service (E3217), so by induction every service has ended when the last owner in `main` has. One exemption stays: a failure that ends a `test` leaves the owners it held.

**Around the wait.**
- A value lent to the service does not exist: arguments move. Locals of the stopping function stay valid through the wait, as in today's `wait()`.
- A reply kept before the stop is awaited after it as before. A `drains` service has answered it; from a `discards` service it may fail with `serviceStopped`, which is in the await's error type.
- A send, a handle taken from the owner, or a second stop after `stop()` is E3102, as after `shutdown()` today.
- The fix for E3919 writes `x.stop()`, in reverse order of binding. A later service, which usually sends to earlier ones, has fully ended before they are stopped.

**If 3b is chosen instead,** the scope is the function, not the block. The wait goes after the return value is computed and before the locals end, on `return`, `throw` and every propagating `try`. A stop in a branch or a loop needs a list in the frame, since the number of services is not known. I advise against it.

## Each door

- **One-shot `_ = spawn W.f()`.** In a service's code: as today, adopted. In a task: the statement runs the factory, stops the service and waits. The declared end applies, so messages that the factory of a `discards` one-shot sends to itself do not run. A program that needs to act while it runs binds the owner and stops it later.
- **An owner moved, returned or held in a record.** The obligation goes with the value, and whoever finally calls `stop()` waits. A record that holds one needs a destructor that stops it, as `HttpServing` has.
- **An owner in a service's state.** `finish` calls `stop()`, which adopts (E3956 requires the `finish`). Adoption happens at the stop, not at the spawn. That is enough, because `finish` always runs before the parent completes.
- **A message, factory or `finish`.** The stopping party is the service. Its message returns, but `stop()`, `stopped()` and `notifyStopped` of the parent all come after the child's end. This meets the rule: a service has no return except its end, and that end waits.
- **A factory that throws** runs in the spawner's task before its service exists, so its stops wait like any task's. The oddity that it counts as held disappears with `runsHeld`.
- **A stop through a handle, or of itself, is `requestStop()`.** The caller is not the owner and does not wait. The stopping scope is still the owner's: the owner is not discharged by the request, so its `stop()` waits. A message that must act after another service's end uses `notifyStopped`.
- **An interface handle** has `requestStop()` for every interface. Each service's table entry carries its own declared end, so StopsNow on an interface goes. As today, a `discards` service with a replying message cannot become such a handle (E3177, `maxon-bin/check/handles.maxon:177-187`, read).

## The unrun body

- It is a body of the message's own declaration, compiled as an implicit function with the message's parameters, which it owns. Ownership (E3919) then demands that each undroppable one is ended.
- It is a new kind of held root beside message, factory and `finish` (`maxon-bin/ast/policies.maxon:406-449`, read), so E3221 and the send rules apply unasked. It returns and throws nothing and makes no deferred reply.
- It runs in the dropped message's turn, where the plain drop is today (`dropUnhandled`, `maxon-bin/ir/services.maxon:1218`, read). The state still exists: the behaviour that ends it is queued behind. The factory has run, since it is the first behaviour. After the body, the reply fails with `serviceStopped`.
- Required on a `discards` service for each message with a parameter that cannot be dropped: one new code replaces E3969. Optional on its other messages. Refused on a `drains` service, where nothing would run it.
- The fix uses `endingOf`, which already finds a type's one way to end (`maxon-bin/check/ownership.maxon:1590`, read). With several ways it names the parameter and writes nothing.
- E3966, E3967 and E3968 stay. Posted, coalesced and shed messages still take nothing undroppable, so the unrun body covers the only way an accepted message is lost.
- For a generic service the need is judged at the declaration with `T` opaque. What `holdsDestructor` answers for a bare `T` is unverified; a test must pin it, and if it answers "droppable" the instance needs a check at the spawn.

## Deadlocks

**No two services can wait for each other's end.** Only an owner's stop makes a parent, owners do not cross, and a state can hold only owners spawned by its own factory or messages. A service that holds another's owner therefore began its spawn first, so the relation is a tree. The runtime still panics on a self-adoption or a second parent (`servicetable.maxon:335-337`, read).

| Shape | Checker | Runtime |
|---|---|---|
| Two services ask each other to stop by handle | accepts | both end; a request waits for nothing |
| Two services own each other | cannot be written (E3217) | none |
| A child awaits its stopping parent | E3221 | none |
| A child being stopped sends to its parent | accepts | the send never parks, and a service that is ending is never slowed, so the parent's backlog does not hold the child; once the parent is closed, sends fail with `serviceStopped` |
| A child holds a deferred reply that the stopper awaits first | accepts | deadlock report, if nothing else can run |
| `await x.stopped()` and nobody stops `x` | accepts | the same report, naming `x` |
| A handler loops, or waits for a socket or timer | accepts | no report: hangs until it ends |
| A handler is blocked in a read of standard input | accepts | no report: the thread counts as running |
| The stopper holds a file lock the child needs | accepts | hangs, as `wait()` does today |

The report is exit 2, `fatal error: all green threads are asleep - deadlock!`, and the chain of waits. It comes only when no thread runs and no timer or event is pending (`runtime/deadlock.maxon:43-58`, read). The last four rows stay hangs. The checker cannot decide them, and a wait that gave up would break the rule.

## Preemption, cancellation, panics, exit

- **Preemption** needs nothing new. If the service ends between the close and the watch, the watch is given at once (`runtime/service.maxon:796-815`, read).
- **Cancellation does not end the wait.** A cancelled coroutine asks what it awaits to end early, and for a service's cell that request does nothing (`asyncRequestCancel`, `runtime/strand.maxon:232-235`, read). Cancelling a coroutine that is in `stop()` therefore takes as long as the service. `requestCancel()` (#788) must keep this.
- **A panic or `Process.exit`** ends the process without waiting, from any thread. The rule is about returning. The scratch registry, which exits from inside a message, keeps working: `main` ends in a call that never returns, so its owners are not left (`maxon-bin/Main.maxon`, read).
- **After `main` returns,** a counted build still drains (#784), but should find no unstarted message. Which parts of that drain become unreachable is unverified; removing them is a separate task, after the second landing.

## Interpreter and fuzzer

- **Interpreter:** `adopt` gives the same answer as the runtime; one stop reads the declared end; unrun bodies run as the runtime runs them. The exactly-once oracle counts a message as handled, or unrun once. New oracle: a service live as `main` returns is a violation.
- **Services lane:** the node type that is stopped both ways splits into a `drains` and a `discards` type. Messages carry a counted token that must end exactly once, by the handler, the unrun body or a failed send. That is #775's request, and this work absorbs it. One-shots and stops from helpers shared by a task and a message are drawn too.
- **Waits lane:** its programs end owners by `stop()` in tasks and in messages.
- Evidence owed: 2,000 programs per oracle for each new surface (declared end, unrun body, stop in shared helpers, one-shot in a task), and one mutation per switch: skip the wait, skip the adoption, swap the ends, skip the unrun body.

## Sound programs it refuses

- Every service without the word, by design. One word fixes each.
- A service that needs both ends (Part 1 says what it does instead).
- A stop in a task that is meant to go on without waiting: write `requestStop()`, and `stop()` later.
- A service with a method named `stop`, or a message named `requestStop` (E3973). `ProjectStation.stop` is renamed.
- An unrun body on a `drains` service.

Newly accepted: a message that stops a child through a helper written for tasks, `HttpServing.stop` among them.

## The compiler's own services

- **`OrderWatch`** (blocked in standard input) is shut down and never waited for. `driver.run` instead ends the ordered command by the exit that never returns, `scratch.ended`, while it holds the owner. `run` already does this for commands that read their input as data (`maxon-bin/driver/driver.maxon:517-524`, read).
- **`ClientInput`** in the MCP server: when a signal ends the session while input is open, `serveOver` exits by `toolchild.exitOnOrder` holding the owner. It has the registry's handle (`mcp/server.maxon:994`, read). That no cleanup after it is skipped is unverified.
- **`Signal`** keeps its use: the board calls `requestStop()`, the lane `await wake.stopped()`, then `wake.stop()`.
- **`StopRequest`**: `isRequested` becomes `stop.isStopRequested()`.
- **`HttpServing.wait`** becomes `await acceptor.stopped()`, then `stop()`.
- `CompileRoot.ended` asks every station first, then stops each, so they still end at once.

## Landings: two, because of the seed

One landing is not possible:
- `maxon-bin` is compiled first by the pinned seed (`maxon-bin/AGENTS.md`, read), and declares 17 services (survey). The seed's grammar has no place for a word there (`Maxon.g4:196-201`, read), and it knows no `stop()`.
- `#if bootstrap(true)` does not help: a branch holds whole declarations, never part of one (`docs/SUBSET.md:4760-4768`, read). It would mean writing all 17 services twice.

1. **The feature.** The grammar, both ends, `stop()`, `requestStop()`, the waits, the unrun body, the runtime, interpreter and fuzzer. `StopsNow`, `stopNow()`, `self.stop()`, `self.stopNow()`, E3952 and E3969 go: `maxon-bin` uses none of them (survey). `stdlib/`, `tests/`, `specs/`, `examples/`, `bench/` and docs move to the new form. A missing word still means `drains`, and an owner's and a handle's `shutdown()` and an owner's `wait()` still compile, for `maxon-bin` and `tools/gate` alone.
2. **The refusal.** A new seed is published from landing 1 and pinned. `maxon-bin/`, `tools/gate/` and `tools/gen/` move. `shutdown()` and `wait()` go, and a missing word is refused. The compiler's services above change here.

Each is green alone. Between them the rule is not yet enforced, so they should land back to back.

## Files

- **Landing 1:** `maxon-bin/syntax/` (grammar, formatter, generated parser), `ast/` (service declaration, `policies.maxon`, built-in rows), `check/` (`services`, `owners`, `ownership*`, `handles`, `functions`, `waits`, `policies`, `fixes`), `ir/` (`services`, `handles`, `runtime_entries.tsv`), `interp/`, `fuzz/`, `lsp/completion.maxon`, `diag/`; `runtime/service.maxon`, `runtime/servicetable.maxon`; `stdlib/services/`, `net/http/`, `system/subprocess/`, `system/process/InterruptAlarm.maxon`; `tools/convert/owners.maxon`; `vscode-extension/`; the corpus; `docs/` (SUBSET, LANGUAGE_REFERENCE, QUICK_REFERENCE, WRITING_MAXON_CODE, MEMORY_MANAGEMENT, STDLIB_REFERENCE, DIFFERENCES, BNF_SYNTAX, COMPILER, `internals/cown-runtime.md`) and the generated site; `RELEASE_NOTES.md`.
- **Landing 2:** `tools/scripts/seed-tag`; the services and stops of `maxon-bin/` and `tools/gate/`; the built-in rows; the refusal and its tests; release notes.
- About 1,000 service declarations in `tests/` and 1,500 in `specs/` change (survey), by a script that matches declarations.
- Release notes, all breaking: the word; the stops; `StopsNow`; a one-shot in a task waits; the reserved names.

## Acceptance: each fails today

1. `main` sends to a `drains` service whose `finish` prints, stops it and returns: all is printed, exit 0. Today the same program with `shutdown()` exits 99 (`tests/library/a-service-only-shut-down-when-main-returns-is-cut-off`).
2. A `discards` service stopped with messages waiting: none runs, each reply fails with `serviceStopped`, `finish` runs. Today the word does not parse, as in every case below that uses it.
3. A waiting message that holds a token with a destructor, on a `discards` service: the unrun body ends it once. Today E3969.
4. The unrun body returns the token to the state, and `finish` ends it.
5. `_ = spawn W.f()` in `main`: the work is done before the next line. Today it may never run.
6. One helper, called by `main` and by a message, stops a service: `main` goes on after the end, the message at once, and its service ends after the child. Today `wait()` in it is E3221.
7. A factory that throws after it started a child: the child has ended when `main` sees the error. Today nobody waits.
8. A cancelled coroutine in `stop()`: the service has ended when the cancel returns.
9. `requestStop()` through an interface handle of a `discards` service drops what waits. Today E3952 without `StopsNow`.
10. Two services ask each other to stop: both end.
11. Errors, each with its fix: missing word; missing unrun body; an unrun body on a `drains` service; a method named `stop`. Landing 2: `shutdown()` and `wait()` get the ordinary unknown-method error.
12. A generic `discards` service at a type that must be closed is refused without an unrun body.
13. `await x.stopped()` with no stop: the deadlock report still names `x`.

Tests that pin a cut-off service after `main` returned (about 25, survey) change to the new outcome, or go where the shape cannot be written.

**#541:** answered by `isStopRequested()`, which has landed; its last open part, the compiler's own `isRequested`, is done in landing 2, and it can then close.

## What the sources taught

- **Go** kills everything as `main` returns, and leaves the wait to the author: `Server.Shutdown` says to make sure the program waits for it to return (`net/http/server.go:3264-3266`, read). It has both ends, `Shutdown` and `Close`, chosen by the caller. Maxon departs on both points, by the ruling.
- **The old compiler** had only the draining end, and drained after `main` (`docs/LANGUAGE_REFERENCE.md` before the rewrite, line 5691, read). It could not drop waiting work.
- **Rust's `thread::scope`** joins at the scope's end. It needs that because threads borrow from the scope; a Maxon service borrows nothing, so the wait can stand at the stop.
- **Erlang** lets a worker's own specification say how it is shut down, and its `gen_server:stop` returns after the end. Both choices here agree with it (Rust and Erlang from memory).

## Refused

- Refused: a wait placed by the compiler at the function's end, because it is invisible, needs a list in the frame, and lets a receiver be stopped while its sender still drains.
- Refused: a wait at the block's end, because a stop in a branch or a loop body would wait at once, which is 3a with the wait hidden.
- Refused: E3221 for `stop()` in a message, because every helper would need two versions.
- Refused: choosing between waiting and adopting at compile time, because a call from another module is not seen.
- Refused: always running a message that holds an undroppable value, because the ruling says that waiting messages are not run.
- Refused: giving a dropped message back to its sender, because the sender may have ended.
- Refused: `finish` receiving the unrun messages, because the service would have to keep them all until its end.
- Refused: a time limit on the wait, because the scope would then return with the service alive.
- Refused: old names kept as aliases (AGENTS.md).

## Residual risks

- A one-shot in a task now blocks. A program whose one-shot needs `main` to act next hangs, or gets the deadlock report.
- A helper that runs code relying on the child having ended is right in a task and wrong in a message, where `stop()` returns first. No error says so; the documentation must, and `notifyStopped` is the remedy.
- A hang in place of silent loss where a handler never returns.
- Conversion of about 2,500 programs shifts the line numbers that the specs pin.

## Settled since, and corrections of the acceptance

**Unverified points, settled**
- `holdsDestructor` answers false for an unbounded `T` and for a type built from it (`maxon-bin/check/policies.maxon:7`). So the need for an unrun body must also be judged per instance, at the spawn. The FOUND that follows is the same hole today.
- `serveOver`: leaving through `toolchild.exitOnOrder` after `discardScratch` skips no cleanup of substance (by reading).
- The drain after `main`: no part becomes wholly unreachable, because a failed `test` still leaves live owners. Nothing is to be removed for it.

**Acceptance on today's main.** Plan heading "each fails today" was wrong for four of them.
- Red for the plan's reason: 1, 3, 5, 6, 7, 9, and of 11 the method named `stop`.
- 12 is red only as `Crate with T`; a message that takes a bare `T` is refused already (E3217). The case takes the `Crate` shape.
- Pass today, so they are must-keep cases and no proof of the change: 2 (with `stopNow()`), 8, 10, 13.
- 4 cannot be written before the syntax exists.
- 10 on `discards` services: if `main` only waits, it deadlocks, since the first stop drops the other's message. The case has `main` stop both.

**The conversion script, dry:** 2,414 declarations (tests 918, specs 1,496): 2,373 `drains`, 41 `discards`. 1,498 pairs of shutdown and wait are rewritten by it. By hand: about 360 shutdowns with no wait, 79 self stops, 37 handle stops, about 95 ambiguous lines, 89 declarations in .fix, .fixed and .fixture files, and programs inside strings. 26 pinned positions shift; 306 rewrites are in programs that expect an error. It parses by pattern and nothing it wrote was compiled.

**Settled while building (2026-12-23)**
- A posted message that a `discards` stop drops runs its `unrun` body when it was queued ahead of the end. Refused: never running it, and forbidding such a body.
- A `discards` service with a replying message may be an interface handle where the error of the requirement already has `serviceStopped`, as `ReplyStopped` has. This amends "An interface handle" under "Each door". Refused: adding that case to every await through an interface.
- An adoption first counts itself on the child, by an exchange that fails once the child has completed, and only then writes the parent: LANDED ce82942d.
- A service asked to stop is let go by whatever slowed it, and nothing slows it again: `drains`, `discards`, unrun bodies of every kind and `finish`. Its end waits only for its own work and the services it stopped as their owner. What it sends arrives in order, once each. This changes the row of "Deadlocks" on a child that sends to its parent. Refused: E3957 or a new code on an unrun body that sends, since `@policy Keep` passes it and holds the end just the same: LANDED a9fdb833.
- `InterruptWatch.cancel()` gives the signals that came and were never taken, so that a watch, and an alarm that is stopped, ends without losing one. Refused: a cancel that raises them again, which takes the choice from its caller: LANDED d24f0e68.
- The refusal (landing 2) is E3908, once per declaration. `maxon fix --choices` writes `drains`; a fix whose own output declares a service (E3134, `rewrite --services`) writes it unasked, since that output has to compile. `shutdown` and `wait` are free names for a service's messages: LANDED 4e357aae (the compiler's services), f641f148 (the refusal).
