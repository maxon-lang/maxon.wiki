# The debugger has one session and three front ends (#411)

STATUS: LANDED (#411)

The issue and its ruling: [maxon-lang/maxon#411](https://github.com/maxon-lang/maxon/issues/411).

## The problem

The REPL, the batch stream (and the MCP server through it) and DAP are three front ends on one `DebugSession`. The session assumes a front end that waits for each answer. Without a change in the session, DAP would grow its own copy of five decisions: how a motion waits, who owns the program's output, which host launches with what environment, who owns a breakpoint and which frame is read, and how a source file is named.

## The design

`maxon dap` is the command, after `maxon lsp` and `maxon mcp`. DAP is a front end on the in-process `DebugSession`. It owns only translation: request shapes, DAP ids (reset at each resume), line and column bases, and its answers while the program runs or after it ends. It has no command table, condition parser, target resolver or state check of its own, spawns no `maxon debug --batch`, and names no platform host.

### Front ends

Each front end builds `DebugCommand` values and calls `perform`. Each renderer of `DebugReply` is one exhaustive match: events, text, DAP.

| Front end | Input | Output | Program output | Program stdin | End |
|---|---|---|---|---|---|
| Batch `--commands=<cmd;...>` or `@file` | the listed commands | JSON events | `output` events | null device | terminates the program |
| Batch `--commands=-` | stdin, one command per line | JSON events | `output` events | null device | terminates the program |
| REPL | the terminal | text | the inherited streams | inherited | terminates the program |
| MCP (through batch) | tool calls | tool results from batch events | `output` events | null device | terminates the program |
| DAP | DAP requests | DAP messages | `output` events (`stdout`) | null device | `disconnect` terminates the program, or detaches when `terminateDebuggee` is `false` |

The Debug Console's `evaluate` runs a command line. Hover, watch and variables evaluate as `print`. `completions` uses the function behind `--complete=`.

Every server reads its input through one reader. `maxon debug --commands=-` reads through the JSON-RPC client input with line framing (a trailing CR is stripped, a last line without an LF is delivered, blank lines are skipped). DAP reads with Content-Length framing. The batch events are written through the stdlib JSON writer, and malformed program bytes become U+FFFD.

### The motion model and stop delivery

A motion begins and lets the program go. The engine holds it as a `PendingMotion` (a run or a walk, a step's walk included). One session operation, `advance(bound)`, moves it forward within the bound the caller gives, and it is the only wait. The one wait for a client message is `awaitClient`.

Stop delivery is a property of the front end:

- **Batch and the conversation** advance to the stop timeout, so their streams are unchanged.
- **DAP** answers the request at once, then advances in short slices between client messages. It sends `stopped`, or `exited` then `terminated`, when the motion settles.

Rules every front end shares:

- A motion while one is pending is refused by `perform`, by state.
- `pause` marks the motion. During a walk it settles the motion as a pause stop.
- A timeout leaves the motion pending. The session fails only if it ends with a motion pending.
- A stop that lands while a front end is waiting for something else heads the next answer.
- The engine is touched only on the session's pinned strand.

### Call-entry rows and hidden inlined frames

A statement whose code is only an inlined call has no code of its own outside the callee's body. The sidecar (mxdbg format 13) writes a `call-entry` row (`MxdbgLineFlagCallEntry`) at the start of each inline site's copy, outermost first, at the call's place, before the body's row; no nop pad is emitted, so `sameExecutable` holds.

A stop carries a `hidden` count of the inlined frames beginning at its pc that it hides until stepped into, as gdb does:

- A breakpoint stop takes the smallest hidden count among the holds that fired; a pause or fault has 0.
- `step` at `hidden > 0` unhides the innermost hidden frame without running the program (`Motion.expose`), or runs over a copy of the runtime's as `next` does.
- `next` and `until` start at the presented line and depth. A walk sets `left` only at a presented depth no deeper than its start, and lands with `clamp(D - startDepth, 0, E)` in the frame it started in, or `E` in any other frame.
- Backtrace, frame numbering, `locals`, `print` and `threads` walk the presented frames.

### Session-owned output

The program's output belongs to the session, and each front end renders it: `output` event lines in batch, `output` events with category `stdout` in DAP, the inherited streams in the conversation. The host face holds the queue, and the session reads it with `takeOutput`. The host prints nothing itself. The queue pushes back on the program at about 4 MiB.

Order rules: in batch, output written before a stop or exit arrives before that command's `ready`; before the `ready` whose state is `ended`, every line the program wrote has been delivered. In DAP, output reaches the client as `output` events ahead of the `stopped` or `exited` that follows it.

### ProgramLaunch and the host face

A `DebugHost` in `debugger/host.maxon` is the one face the session sees. `hostChoice(target)` picks it at run time, and a host that the debugger does not support answers a refusal that names the target. The session carries no check of its own for which hosts it runs on.

`DebugHost` is an interface that bounds the engine's host: `DebugEngine uses H where H implements DebugHost`. `launchOn(kind)` is the one exhaustive match over `hostChoice`'s served kind, and it calls the generic `drive` with the concrete host, so a new host fails the build until it implements every requirement. It is a generic engine over the host, since a match binds a union payload read-only (#646), and an interface value can hold neither a promise (E3919) nor meet a `ProgramMemory` bound (E3017). The front ends never name the type parameter: they reach the engine only through the session's entry, `runSession`, which takes the served `HostKind`.

A `ProgramLaunch` is the one launch description every front end fills: executable, arguments, environment additions, working directory.

| Front end | Fields |
|---|---|
| `maxon debug` | `--env=NAME=VALUE`, `--cwd=<dir>` |
| MCP `debug_start` | `env`, `maxProcs` |
| DAP `launch` | `env`, `cwd`, `maxProcs` |

`maxProcs` becomes `MAXON_MAX_PROCS` in one function (`maxProcsAddition`, over `ir.maxProcsVariable`). The Linux and macOS hosts implement `DebugHost` and touch no front end.

DAP's `launch.program` is a debug-info executable, a `.maxon` source or a project directory. A source or a project is built by a child run of the adapter's own executable into its scratch directory, removed at the end and swept at the next start. The debuggee build's command line and output path are one function, `debuggeeBuild`, which MCP shares. `trace: true` builds with `--debugstream`.

### Breakpoint owners

Every breakpoint hold has an owner, `console` or `editor`. A command line is `console`. DAP's `setBreakpoints` and `setFunctionBreakpoints` are `editor`, and each replaces the editor's holds for its source.

A trap stands while any owner holds it. Each hold has its own condition, as Delve's breaklets do. An editor clear lifts only the editor's hold, and the trap goes when no purpose or hold remains.

A DAP `condition` goes through the one condition parser (the split is at the last `" if "`). A refused condition makes an unverified breakpoint whose message is the refusal (`commandLineRefusal`). `hitCondition` and `logMessage` are not advertised.

### `frame`

`frame <n>` selects a frame of the focused thread, numbered logically (an inlined call is a frame). `print` and `locals` read in that frame, and the locals of an outer frame are found by the inline site. `finish` acts on the selected frame, as gdb does (extending R7: a function's own body runs to its physical frame's return, an inlined body in the stopped frame walks out from its presented depth, and one inlined into an outer physical frame runs to that frame's return and then walks out). A motion or `gt` clears the selection. An outer frame's local whose place cannot be recovered answers `unavailable` with a reason.

The MCP row is `debug_frame`. DAP's `scopes`, `variables` and a `frameId` evaluation select the frame first; DAP's `stepOut` (which names a thread, not a frame) sends `frame 0` before `finish`. There is no frame-locals entry beside the command set.

### The one source-path resolver

`SourceFiles` is the one place a source file is named. It answers `label` (the short name), `path` (the full source path) and `filesNamed` (which indices a user's name matches). A reply carries the sidecar's file index, and each front end renders the label or the path: DAP's `source.path` is the full path. A breakpoint's file matches a full path that names the same file, compared as the host compares paths (`FilePath`). The DAP translator handles no paths.

### Debug Test's verdict

DAP `launch` takes `test: {path, select}`, where `select` is the token `maxon test --list --json` reports. The adapter builds the tests, stages the binary and its sidecar in its scratch directory, and runs the one selected test under the debugger.

The compiler decides the result. The test runner exports one function, `testVerdictOf`, over its own exit codes, and the adapter ends the run with a `maxonTestVerdict` event: `passed`, `failed`, `leaked` or `errored`. The editor maps the verdict and keeps no copy of the protocol. A run the client terminates sends no verdict.

### Not served

`attach`, `restart`, data breakpoints, exception breakpoints, `setVariable`, `stepBack` and `disassemble` are each refused by name. On a host the debugger does not support, `launch` answers the refusal and the server stays up until `disconnect`.

Changes to the batch and MCP streams that this design makes are documented in the CLI reference.

## Ruled out

- A DAP command table, condition parser, target resolver or state check.
- DAP spawning `maxon debug --batch`, and DAP code that names a platform host.
- A second wait loop in DAP.
- A frame-locals entry beside the command set.
- A dedicated command-source interface for the stdin reader: it would have one implementation, and the wait loop could still not name what it waits on.
- Path handling in the DAP translator.
- An interim wrapper around the REPL as the editor's debugger.
- A nop pad emitted per inlined site: it breaks `sameExecutable` (call-entry rows replace it).
- Always finishing frame 0 regardless of the selected frame.

## Prior art

Delve serves its RPC and DAP servers and its terminal as front ends over one debugger service; this design adopts that, and its breaklets for breakpoint holds. The old compiler's debugger kept a motion pending and delivered a stop with the next answer; this design adopts both. gdb/MI ends each answer with a prompt line and carries target output as records in the same stream, which batch's `ready` and `output` follow.
