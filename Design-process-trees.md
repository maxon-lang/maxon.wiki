# A run's process tree on every host: held groups on macOS

STATUS: LANDED 763c9479 (2026-12-13); an attached run ends with its program: LANDED bf92115d9 (2026-12-16)

The design issue: [maxon-lang/maxon#660](https://github.com/maxon-lang/maxon/issues/660). The red it fixes:
[maxon-lang/maxon#658](https://github.com/maxon-lang/maxon/issues/658). It extends the ruling of
[#629](https://github.com/maxon-lang/maxon/issues/629), recorded in [Design-run-tree-reaper](Design-run-tree-reaper), on
Windows and Linux, and gives macOS a rule of its own (ruling A). A run's tree ends with its program by the ruling of
[maxon-lang/maxon#504](https://github.com/maxon-lang/maxon/issues/504).

## The rule on each host

- **Windows and Linux:** a run's tree is every process its child starts, and every process they start, at any depth,
  whatever became of their parents. A detach made inside the tree belongs to it. Windows holds it by the run's job
  object, which nothing inside it leaves; Linux by the run's reaper, a child subreaper that every process of the tree
  descends from. A stop is applied on the return to user mode, after an exec or a fork completes, so a confirmed stop
  is exact.
- **macOS (ruling A):** each start has a group of its own, led by the run's anchor, which the child joins; a run's end
  reaches that group. A run's tree is the live members of the process groups the run holds, and nothing else. A group
  that the child's own starts lead is the child's to end, not the run's. A process that leaves its group (`setpgid`,
  `setsid`, a detach made inside the tree, the child of a nested Maxon run) is outside the tree: every end leaves it
  running and none reports it.

A program's own `runDetached` belongs to none of its runs on any host. A member's detach (a process of the tree that
starts one) stays in the run's tree on Windows and Linux; on macOS it leaves the held groups (#660 A). A deadline,
`StreamingSubprocess.endTree()`, an open process's handle end (`killTree`, `__Builtins.processEndTree`) and the end of a
program's own descendants (`Process.endDescendants`, the exit gate of a test) hold the same rule on each host.

## An attached run ends with its program

Every attached run's tree ends with the program that started it, however the program dies, on every host. No caller
asks for it, and no command lists it. Only the program's own `runDetached`, which is not a run, outlives the program.

A finished or released run keeps its tree until the program ends or the tree is empty: a run that has returned is still
held, and what it left running ends with the program.

An end at a program's exit names none of the trees of the program's own attached runs: they end with the program, and
the exit's end waits for them within its bound (Linux `orphanExited`, macOS `roleAwaited`).

- **Windows** (the floor is Windows 10): the program puts itself, once at its start, in a job of its own
  (`KILL_ON_JOB_CLOSE | BREAKAWAY_OK`), whose one handle is non-inheritable and never closed. An attached child is
  created `CREATE_SUSPENDED` with no job list, so it is inside the program's job; it then joins its run's outer and
  inner jobs, is watched, and is resumed, so it runs only inside its run's jobs. The outer job is kill-on-job-close and
  only the program holds its handle, so no child inherits it and the program's end closes it. A finished run's job
  whose tree still runs is kept in a set the program owns, swept by the job's active-process count; no job message is
  relied on. A guarded detach is created `CREATE_SUSPENDED | CREATE_BREAKAWAY_FROM_JOB`, joins its guard (a
  kill-on-close job), then its pid-named job, is resumed, and only then is the guard's kill lifted. Its one instant in
  no killing job is between its creation and its joining the guard, and it is suspended then. A refusal of any step
  ends the child. `PROC_THREAD_ATTRIBUTE_JOB_LIST` is not used: `CreateProcessW` refuses it with
  `ERROR_ACCESS_DENIED` for some packaged (MSIX) programs, which a creation inside the program's job starts without
  trouble.
- **Linux:** the run's reaper watches the program's pidfd. When it fires, the reaper ends the subtree through
  `endBelow`, the one routine that ends a tree, before it exits.
- **macOS:** the anchor is started first and leads the group; the child joins it. A start pipe per run keeps the
  anchor until the child has joined. On the program's end the anchor ends its group by the loop of "An end: kill, list
  again, repeat" below, then exits.

**A replaced program file on macOS:** the anchor is this program's own image, started by its file id and never by a path. A program whose file was replaced or deleted therefore starts no attached run until it is started again, and the error says so. A helper process that would outlive an upgrade was refused by the maintainer: it would be a second process for every program that can start others.

The cost of a run's start, measured with and without the change: unchanged on Windows and Linux, about +9% on macOS.

## A kill of a process that has ended

A kill of a process whose exit is under way, or that has ended, answers `notFound` (Go's `ErrProcessDone`), never an
error of its own. On Windows the process's exiting flag says so, since `TerminateProcess` returns `ACCESS_DENIED` for a
process in that state.

## Why macOS has no reach past its groups

Every name the kernel keeps for a process past its parent's end is one the process can leave by its own act: the
group (`setpgid`, `setsid`), the session (`setsid`), the parent unique id (an exec after the orphaning). Only
coalitions (privileged) and a subreaper (absent) lack that property. A reach by parent, by parent unique id or by a
mark in the environment is therefore a heuristic with a hole, and each such reach is gone: the ledger, the `D<pid>`
sweep, the parent-unique-id link and the walk by parent. What remains is exact: a group the run holds.

## Held groups

A group is held by its leader while the leader is this program's child and unreaped, alive or a zombie, or by an
**anchor**: the program's own image, started again with the reserved marker `\x01maxon-anchor`. An attached run's
anchor is started first and leads the group, and the child joins it; a start pipe per run keeps the anchor until the
child has joined. An anchor runs before the scheduler with raw calls, reads a pipe from the program and writes to the
null device, and exits when the program ends (after ending its group) or once its group has no live member but itself.
No end answers an anchor, as no end answers a Linux reaper; it is ended with its group. An anchor is not a parent.

One membership predicate (`adoptRound`) serves every end: a process is in the tree when it is a live member of a held
group.

## A group's id is used only while held

A group's id is signalled (`kill(-g)`) or listed (`kern.proc.pgrp`) only while it is held. No other code signals or
lists by group. This is Go's rule (`os.Process.Signal` sends nothing after `Wait`) extended from a pid to a group; Go
admits that on darwin a signal can reach the wrong process (`os/wait_unimp.go`), and Maxon closes that case.

A group-leading child is reaped one way only:

- **A wait's reap** (an attached run, which needs `wait4`'s usage) reaps a child that does not lead its group: the run's
  anchor leads and holds it.
- **Any other reap** (a renounced run, a detached child: the event queue's) leaves the leader a zombie, looked at
  again on a timer, until its group has no other live member. The program's end settles the held zombies.
- A group that kept a live member but could not be held makes the end that needs it "not seen": it answers
  `treeNotEnded`, never silently.

No test can force a pid's reuse; the "never unheld" half rests on review.

## An end: kill, list again, repeat

An end opens each live member of the held groups by its unique id, then stops, kills and waits for each by that
identity, newest first, the child last with its group, lists the groups again and repeats until each lists no live
member but its holders, bounded by the end's deadline (five seconds), past which it answers `treeNotEnded`, never
silently. A child that a stopped leader is forking is still in creation: neither a listing of its group nor the
group's SIGKILL reaches it. Its forker is live in the group, so the group lists a live member until the forker has
ended; by then the fork has completed, and the child is listed while the holder keeps the group's id from being
reused. So the loop is exact.

## A start whose child's exit cannot be watched (658-c)

A macOS start whose child ran but whose exit the kqueue refused to watch ends the child's tree before it fails. When
that end does not finish, the start fails as a tree not ended: `MxSubprocessError.treeNotEnded(cause, …)` with
`TreeEndCause.start`, where a deadline's has `TreeEndCause.deadline(elapsedMs)`. `deadlineFired()` answers from the
cause: false for a start, true for a deadline. `__Builtins.runProcess` makes the same start and throws
`RunProcessError.treeNotEnded`.

## The name a lost stop gives

On macOS a SIGSTOP that meets a process inside its exec is lost: the stop reads as confirmed, and the process runs on
in its new image until its kill. So the name an end reports for such a process can be the image it was leaving. The
name is only a message: no decision reads it (Linux's "never answer a reaper" reads the arguments). No exact source
exists for an unprivileged caller.

## Nested Maxon runs: the exit handshake

A `maxon <command>` child runs programs that lead groups of their own, which the parent's end of the child's group does
not reach on macOS. So a parent never ends such a child by a signal: it orders the child to end, and the child ends
what it runs by its host's exact end. The handshake is the same on every host.

- **The parent** (the MCP server's calls and its debug session, the LSP relay's compiler) starts the child as a
  `toolchild.ToolChild`: `maxon --exit-on-stdin-eof <command>`, its standard input a pipe the parent holds. To end it
  (a bound, a cancel, a client's end), the parent closes the pipe, waits for the child's exit within the one end bound
  (abi.tsv's `treeEndBoundMs` plus an exit allowance), and then ends what is left of the child's tree. The wait guards
  against a misbehaving child only: no timer decides a correct child's outcome. An event that ends several children
  closes every pipe first and settles each against one shared deadline, so it waits one bound, not one per child.
  At a deadline, a parent may ask the child for its dump before the order (the VS Code extension does: it waits a
  moment for the dump, then gives the order; a cancel gives the order at once). The child's exit by the dump ends its
  attached runs, as any exit does.
- **The child** takes the end of its input as the order. Every command takes `--exit-on-stdin-eof`. `debug`, `lsp`,
  `mcp` and `dap` read their input as their own, so its end is their usual end, and they exit with their usual code.
  Every other command has one watch read its input, which then carries the order alone: no program the command runs
  reads it. The order's exit (`toolchild.exitOnOrder`) ends the process's descendants, removes every scratch
  directory and temporary executable the command made, and exits `130`, or `7` where a program could not be ended.
- **The registry.** Maxon has no process-wide mutable state, so the scratch directories and temporary executables are
  held by one service, `scratch.Registry`, spawned at the entry point and carried in the driver's options. Each maker
  registers a path before it makes it and withdraws it once it has removed it. The order closes the registry first,
  and a command that ends by itself asks the registry, which never answers after the order: so exactly one of them
  decides the exit.
- **The debugger under the order.** `debug` under `--exit-on-stdin-eof` takes the end of its input as the end of a
  pending motion's wait as well: between slices of the wait it reads its input without waiting, holds a line read
  meanwhile for the next command, and ends the wait at the input's end, so the parent's close is never held for the
  motion's `--stop-timeout`. The session then ends with the motion pending (exit `1`, as the CLI reference documents)
  and waits for no program: the order's exit ends what the session leaves.

## The exit's end of the descendants

`Process.endDescendantsForExit()` is the end a process makes as it is about to exit. It closes the process to new starts
(a latch: a start after it waits until the process exits and never begins), waits for the starts already on their way,
and then ends and answers every descendant as `Process.endDescendants()` does. So no child started before the exit can
be missed, and none can start after it.

## A traced child's SIGHUP

A traced child on macOS is created suspended (`POSIX_SPAWN_START_SUSPENDED`) until its debugger resumes its task. The
runtime gives it a group of its own in its starter's session. When the starter exits through the exit's end, the end
kills the stopped child, which needs no resume. When the starter dies without one (a crash, `SIGKILL`), the child's group
is orphaned, and the kernel sends a stopped member of an orphaned group `SIGHUP` and then `SIGCONT`. So the traced child
takes `SIGHUP`'s default action (`POSIX_SPAWN_SETSIGDEF`) even when its starter ignores `SIGHUP`: the signal ends it,
where an inherited ignored `SIGHUP` would let the `SIGCONT` resume it, untraced. Every other child keeps an inherited
ignored `SIGHUP`, as Go's children do. A runtime test holds the starter before the resume, ends it both ways, and finds
no child left.

## Refused

- **`PDEATHSIG`.** It belongs to a thread, not to the program.
- **A per-command list** of the runs that end with the program. Whether a run ends with its program is a property of
  every run.
- **Any process listing or time grace** to find or to wait for a run's leftovers.
- **A signal and a grace in place of the handshake** (SIGTERM, then a kill after a grace). A grace that decides a
  correct child's outcome is a timer deciding correctness; and inner starts cannot be kept in the outer group.
- **A pid-named list file of scratch paths, under a lock.** It is a second store, outside the process, for state the
  process owns.
- **`PT_ATTACHEXC` or a session of its own for a traced child.** The attach needs `get-task-allow`, which an ordinary
  program lacks (`EPERM`); a session of its own has no orphaned-group rule, so its stopped child stays stopped.
- **A reach past the held groups** (by parent, parent unique id, the tracking's environment mark, or a ledger of
  groups that are not held). Each has a hole a process opens by its own act, and a ledger's gap is real: a long-lived
  harness wraps macOS's 99999 pids.
- **The leader's unique id as the reuse check.** Not exact: a reused group whose leader has also died passes it.
- **Stopping again on an exec.** It narrows the race and never closes it.
- **`EVFILT_PROC` with `NOTE_TRACK`.** `ENOTSUP` on macOS 26. `NOTE_FORK` and `NOTE_EXEC` per member give no child's
  id, so linking still races.
- **A session per run.** The child must be born in the session, so a per-run parent must start it, with the status
  relayed; it takes the controlling terminal from every child, and it still leaves anything that calls `setsid`
  itself. XNU has no listing by session.
- **Coalitions.** `EPERM` for an unprivileged process.
- **Keeping the leader a zombie past a run's wait.** A wait's usage comes only from `wait4`; `proc_pid_rusage` gives
  other figures and is a new import, which means a seed.
- **A runtime environment variable or a test-only builtin to force a start's tree failure** (658-d). The runtime test
  holds the start through the scheduler's test holds, and the stdlib's mapping is pinned by a library test.
