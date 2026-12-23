# A run's tree: one rule on every host, and a reaper for each Linux run

STATUS: LANDED 3db693b1 (2026-12-11)

The issue: [maxon-lang/maxon#629](https://github.com/maxon-lang/maxon/issues/629). Its first part (the end walks a
process's children, no round cap) landed at d0fbf459; this page records the second part and the rulings made while
building it.

## The rule

A run's tree is every process its child starts, and theirs, at any depth, whatever became of their parents. A detach
made inside the tree belongs to it. A program's own `runDetached` belongs to none of its runs. A deadline and
`StreamingSubprocess.endTree()` end the tree.

- **Windows:** the run's job holds the tree.
- **Linux:** the run's reaper holds it: every process of the tree descends from the reaper, so none escapes by losing
  its parent.
- **macOS:** the end kills the process groups it reaches, with no exemption for a session leader. Limit: a process
  whose parent ended before the end began and that is in none of the reached groups is left; the window in which an
  id the end listed is taken by another process is documented.

## The reaper protocol (Linux)

- Only an attached run gets a reaper; a `runDetached` child is started as before.
- The program opens its own pidfd before the clone. The relay is one `AF_UNIX` `SOCK_SEQPACKET` socketpair, close-on-exec
  on both ends; the clone child clears close-on-exec on the relay end and the pidfd only, runs the child's start steps
  (writers closed, signal actions reset, streams on 0..2, directory, file limit, mask), `setpgid`s, and execs
  `/proc/self/exe` with argv `[maxon-reaper, <marker beginning with 0x01>, relayFd, pidfd, path, childArgv…]`. The
  reaper leads its own group, so a terminal's Ctrl+C never reaches it.
- In reaper mode (checked first in the runtime's entry, before any scheduler or thread exists) the process names itself
  `maxon-reaper`, sets `PR_SET_CHILD_SUBREAPER`, starts the child through the shared start code, learns its exec
  succeeded from its own close-on-exec status pipe, then makes 0..2 `/dev/null` and closes every other fd by walking
  `/proc/self/fd`.
- Records: START {pid, errno}, which the launch blocks on; STATUS {status, rusage} from `waitid(WEXITED|WNOWAIT)`;
  REAPED {childless} (below).
- A binary started with the marker but missing either fd exits 127 with a fixed message. The reaper's own exec failure
  fails the start with `spawnFailed` naming `/proc/self/exe`.
- Refused: fixed fd slots (3..7) for the relay and pidfd, since a `dup3` there overwrites fds the program inherited,
  which a run's child inherits; opening the program's pidfd in the reaper through `getppid` after the exec, since the
  vfork parent has resumed by then; `close_range`, which needs Linux 5.9 above the 5.3 floor.

## Pin and release

- The reaper holds the child unreaped (`WNOWAIT`) until the run lets it go. Whether the child has exited is the STATUS
  record having been read, never `wait4` or a signal probe: a signal to a pinned zombie succeeds. The run still takes
  the child's pidfd at start, as its identity for signals and the walk. `treeEnded` is STATUS received and a walk from
  the reaper listing nothing live. Refused: a report from the reaper, a second source of truth.
- Releasing a run whose STATUS was read is synchronous: the program shuts its relay end for writing, the reaper reaps
  the child and sends REAPED {childless}, the program reads it, waits for a childless reaper itself, and closes the
  relay. When the call that lets go of a waited run returns, its child is reaped; if it left no descendant running, no
  process of the run remains. Releasing a run never waited for stays a close of the relay. Refused: an asynchronous
  release with a documented race (every check made after a run would depend on timing); synchronous in `run` and
  asynchronous in streaming (the same decision made in two places); polling the child's pidfd for its reap.
- A reaper killed from outside: relay EOF before STATUS gives `statusLost`, decided by record order; the run then waits
  on the child's pidfd and an end walks from the child only. EOF in place of REAPED: the child's exit was read and the
  next subreaper reaps it; the program does not wait.

## Lifetime

The reaper exits when its program ends, and once released with no child left. It reaps each child but the pinned one by
`P_PID`, never `P_ALL` (the pinned zombie would be returned again and again). Refused: a reaper that lives until its
program ends (N runs would keep N processes).

## Who walks, and ends and reapers

- The program walks from the reaper's pid with the first part's primitive; every member is opened by pidfd and start
  time, stopped, confirmed stopped, named once stopped, killed and waited for; no signal is sent by group id on Linux.
  Refused: asking the reaper to end its tree (a second end implementation, with no scheduler, test doors or count).
- An end never stops, kills or answers a reaper of this program's runs: it passes through it, ends what is below, and
  leaves it out of its report and of the nothing-left check, until that reaper is waited for. Another program's reaper
  in the tree is an ordinary member, stopped, killed and waited for, and never answered. Refused: making a dead
  program's reaper exit synchronously with its program (a walk could still fall between the death and the exit);
  waiting for such a reaper before the walk.
- A listed child that is gone when the end opens it, or is no longer a member's child, makes the end list again, so its
  children, moved to a subreaper above, are found.
- The examined count of a run's end is the reaper plus every distinct process the walk lists.

## Latency

A Linux run pays one more clone and exec of the program's image, and the release round trip: `/bin/true` from 432–474
µs to 752–790 µs median under WSL. Refused: an exec of a separate image or a memfd copy, the trampoline #629 refused.

## The Windows child console

The runtime decides once, where it creates a child: a program with no console (`GetConsoleCP() == 0`) starts its
children with `CREATE_NO_WINDOW`, so each gets a console with no window, which its own console children share; a
program with a console shares it, unless `windowsHideWindow` asks for a hidden console of the child's own. A detach
gets `CREATE_NO_WINDOW` in place of `DETACHED_PROCESS`, under which every console program it started opened a window.
The hidden console's host (`conhost.exe`) is a member of the run's job: an end ends it and does not answer it.
Refused: always `CREATE_NO_WINDOW` (a terminal program's children would leave its console and lose Ctrl+C); a public
show/hide option; fixing only the tests that showed it.

## The WSL launcher (landed 4e11c5ef)

WSL's per-launch `Relay` process is a child subreaper. When a process it adopted ends, it loops on `waitpid(-1)`; a
launched program that writes its last line and exits during that loop is reaped with it, and Relay sends status 0 and
shuts its output sockets without draining the program's pipe: the tail is lost. So a Linux program started from Windows
through `wsl.exe` never runs as Relay's direct child: it runs under a launcher of ours.

- The launcher is the program's own image, started with a second form of the reaper's marker (`maxon-launch`), checked
  at the same entry before any scheduler exists. It sets `PR_SET_CHILD_SUBREAPER`, starts the program through the
  reaper's start code, reaps every other child by id, then reaps the program and exits with its status: an exit code
  unchanged, a death by signal re-raised on itself (default action, no core), an exec failure 127 for ENOENT and 126
  otherwise, naming the path. Catchable signals it receives are forwarded to the program; it exits only after it.
  WSL hands a death by SIGPIPE on as the ordinary exit code 13, so the launcher reports the signal apart, in a frame of
  its own, before it re-raises: a reader tells exit 13, exit 141 and an end by signal 13 from each other (820bf05a).
- The marker byte is made inside the distribution (`exec <exe> "$(printf '\001maxon-launch')" <exe> <args>`), never
  passed through `wsl.exe`'s command line. One builder in the library (`Wsl.maxonProgram`) spells it, and every caller
  starts a Maxon program under WSL through it; `Wsl.distributionProgram` starts the distribution's own programs, which
  cannot be their own launcher.
- Every Linux image carries the launcher (~7 KB of code): whether an image will be run under WSL is not a property of
  the program. The reaper's own serving code stays behind its reach witness.
- Refused: an environment word making the program itself a subreaper under WSL (it would change the program's own view
  of its children under one runner only); reusing the reaper mode as it is (it needs a parent's relay); a separate
  helper image staged in the distribution (#629 refused one); only reporting the behaviour to WSL.

## What else this changed

- A run's child on Linux is a child of its reaper: `getppid`, `/proc`, `ps` and `Process.list()` name `maxon-reaper`,
  whose parent is the program; `PR_SET_PDEATHSIG` fires when the program ends. A start needs `/proc` mounted.
- The sampler waits as tracer for every ended thread it traces but a started process's own main thread, so no traced
  zombie is left invisible to its parent.
