# Runtime audit against Go: every file in `runtime/` at origin/main 517439942e

This audit covers all 84 entries under `runtime/`. It also covers the emitted-code files that hold the runtime's signal, fault, entry and switch mechanisms: `maxon-bin/backend/{entry,entry_arm64,entry_linux,entry_macos,green,green_arm64,interrupt}.maxon` and `stdlib/system/sampler/`.

**How it was read**
- The code came from a `git archive` of origin/main.
- Go came from a sparse checkout of golang/go master 8b66a5f5 (2026-12-11).
- Ten read-only auditors each read a slice of files in full against the Go functions named below.
- I re-read the load-bearing claims myself. They are marked **[v]** with file:line. Everything else is the auditor's reading, with its cite.
- Nothing was built or run.

**State of #678 on main:** parts 1 and 2 have landed (97b7102e6a lock_spinbit and sema; 0febde6aac injectglist). `sched.maxon:1345-1634` now holds `lock2`/`unlock2`/`semasleep`/notes. Parts 3–5 are open.

**Stale comments left by part 1:** `debugstream.maxon:13` and `:98-99` still say the stream's lock is "a spin: the runtime is never preempted" **[v]**. Fix them in the next runtime commit.

---

## 1. The table

Verdicts: C = COPIES, J = JUSTIFIED, D = DEPARTS (Pn is the part in §2), K = known (#678 / #671), F = Maxon-only feature (no Go counterpart; its locks and waits were still judged), A = algorithmic.

### Scheduler, green threads, monitor

| File | Mechanisms → Go counterpart | Verdict |
|---|---|---|
| sched.maxon | `scheduleLoop`/`findRunnable` → proc.go schedule/findRunnable: C.<br>Run queues, runnext, `runqGrab` backoff, global queue → runqput/runqget/runqgrab/globrunqget: C.<br>`stealWork` → stealWork: C, but visits idle procs with no idlepMask and no coprime stealOrder (P14 nit).<br>Spinning → resetspinning: C, but no `needspinning` (P14).<br>`injectGreenList` → injectglist: C (part 2), but no trailing wakep and the first readied goes to the tail (P14).<br>Idle lists, `handOffProc`, `takeThreadFor` → mput/mget/handoffp/startm: C.<br>`lock2`/`unlock2`/semasleep/notes → lock_spinbit.go, os sema: C (part 1), but WaitForSingleObject/SetEvent/pthread results are dropped at 1562/1582/1566-1589 (P15).<br>`newThread` → newm: no maxmcount and no template thread (P15).<br>`workerCount`/`MAXON_MAX_PROCS` → GOMAXPROCS: C, but there is no procresize (P20).<br>Timer steal every search: J (recorded; comment holds). | C / D |
| green.maxon | park/ready/markReady, permit → gopark/goready: J (permit replaces gopark's commit callback, which lock-free word waiters cannot use).<br>`execute`, `finished`, `requeue` → execute/goexit0/goschedImpl: C. The `requeue` alone-skip of wakep is J (measured; maintainer's call).<br>`enterBlocking`/`exitBlocking` → entersyscall/exitsyscall: C.<br>`stopFinding` → isAsyncSafePoint: D, no stub-frame headroom check (P11).<br>Pin and unpin → LockOSThread: D, the thread is not retired when its pinned green thread exits (P15).<br>Free record and stack lists → gfget/gfput: D, held on the one scheduler lock and moved one at a time (P22).<br>Stack pool pages: K part 4. `heldBack`: K part 5. | C / J / D / K |
| monitor.maxon | sysmon, `retake`, `preemptOne` → sysmon/retake/preemptone: C.<br>`askAgain`: J (documented).<br>Windows `preemptThread` → os_windows.go preemptM: D, no CONTEXT_EXCEPTION_REQUEST safety test (P11).<br>SIGURG `preemptThread` → signalM: C.<br>`takeExitClaim` → suspendLock: C (lock2 after part 1).<br>10 ms idle wake: K part 3. | C / D / K |
| dump.maxon | SIGQUIT/Windows dump → sighandler, crash, tracebackothers: exit 2 is C. It lists no green threads, wait reasons or stacks: D (P10). The writer thread is K part 3. | D / K |
| deadlock.maxon | `checkDead` counts → checkdead (mcount−nmidle−nmidlelocked; timer and event-waiter tests): C. The abort itself (code 92, no listing, aborted under the scheduler lock) is D (P10, plus a user question in §4). | C / D |
| quiesce.maxon | `Scheduler.quiesce` → none. Consistent with checkDead. | F |
| mutex.maxon | → sync.Mutex over sema.go: state word, starvation, 4×30 spin, LIFO requeue: C.<br>No `goyield` handoff in starvation mode, and `canSpin` lacks the `ncpu<=1` test: D (P14). | C / D |
| parallel.maxon | fork-join → goroutines + WaitGroup over sema: C in substance. One waiter, the permit, a lock2 error lock. | C / F |
| strand.maxon | baton → lock/gopark/goready: C.<br>`endProcess`/`mainBody` → runtime.main tail: D, no `panicking` park (P10). | C / D |
| service.maxon | Gate, backpressure, posted records, replies: F.<br>Mute ring and parked senders → hchan sendq/recvq: C.<br>Armed list → notifyList: C.<br>Watchers list on the global scheduler lock, scanned at every completion: D (P17).<br>Unmute wakes one entry per lock hold: D (P17).<br>`servicePutPending`: K part 1 (landed). | C / F / D |
| servicetable.maxon | Table lock (lock2): C. Type-stable segments, QSBR reuse, generation handles: J (no collector; stale handles must be detectable). | C / J |
| mailbox.maxon | MCS cown queue: J (Verona design). `handOn` → runnext handoff: C. `linkedSlot`: K part 1. | J / C / K |
| frozen.maxon | atomic shared count: J (no collector; the count is ownership). | J |
| timers.maxon | Per-P 4-ary heap, t.mu/ts.mu order, zombies, modify/updateMinWhenModified, adjust, check/run, wakeNetPoller, timeSleepUntil → time.go: C.<br>No `cleanHead` in maybeAdd: D (P17).<br>Sleep arms before park: J (permit).<br>No timer take on procresize: J only while procs are never destroyed (P20 changes this). | C / D / J |

### Signals, exceptions, entry and exit

| File | Mechanisms → Go counterpart | Verdict |
|---|---|---|
| interrupts.maxon | Hub, lazy install, restore at last cancel, pending word plus one event wake → os/signal sig.go signal_recv/sigsend/sigenable/sigdisable: C.<br>Hub thread unblocks the signal → ensureSigM: J.<br>`runtimeSignals` refuses SIGCHLD, SIGPIPE and RT signals 34+, capped at 32 → sigtable _SigNotify: D (P11).<br>`hubMade` and the `ending` loop wait by greenYield: D (P13).<br>Windows console control → ctrlHandler: C. | C / J / D |
| linux_green.maxon | epoll, eventfd break, user events, pidfd watch → netpoll_epoll.go: C.<br>The pidfd_open-missing branch panics where Go falls back to wait4 on a thread: D (P18).<br>Clock by raw syscall, not vDSO: D (P19).<br>SIGURG thread mask → minitSignalMask: J.<br>Stack map plus guard: J (fixed stacks). | C / D / J |
| macos_green.maxon | kqueue, EVFILT_USER, EVFILT_PROC → netpoll_kqueue.go: C, except: EV_EOF on the read filter does not ready a write waiter, and ETIMEDOUT panics **[v] `macos_green.maxon:155-170`** (D, P7).<br>`pthread_kill` → signalM: C. Clock: C. | C / D |
| output.maxon | Unbuffered writes to fd 2, no allocation → print.go gwrite/writeErr: C.<br>Panic, fatal and abort write before the exit claim **[v] `output.maxon:93-110`**, with no `panicking`, no paniclk and no traceback: D (P10).<br>Windows `writeHandleBytes` does one WriteFile with its result ignored **[v] `:35-40`**: D (P12).<br>`dieOfSignal` → dieFromSignal: C.<br>Exit door → exithook/exit: C. | C / D |
| coverage.maxon | Dump at exit and fault → coverage exit hooks: F. Go's error reporting for a failed write could not be read (§4). | F |
| ulimit.maxon | Raise soft to hard, darwin cap → syscall/rlimit.go: C.<br>Linux child restore is unconditional **[v] `ulimit.maxon:63-65`**, where Go restores only if the current limit is the value it set: D (P16).<br>macOS child inherits the raised limit: J (posix_spawn has no rlimit attribute). | C / D / J |
| backend/entry.maxon | Windows entry, TLS, VEH, stack guarantee → osinit/initExceptionHandler: C.<br>The VEH converts by exception code only and never tests the faulting PC against program text **[v] `entry.maxon:615-630`**: D (P11).<br>No SetErrorMode/WerSetFlags (`git grep` finds none) **[v]**: D (P11).<br>No lastcontinuehandler: D (P11).<br>The fault line is written before the claim: D (P10). | C / D |
| backend/entry_linux.maxon | rt0, settls, sigaltstack, fault actions → rt0_go/minitSignalStack/initsig: C.<br>Only SEGV, BUS and FPE are handled (no ILL, TRAP, ABRT, SYS): D (P11).<br>32 KiB signal stack with no guard page: D (P11).<br>Clone without a mask block: J (handlers read no thread state). | C / D / J |
| backend/entry_arm64.maxon | The same as entry_linux on arm64 Linux and macOS: same verdicts. | C / D |
| backend/entry_macos.maxon | pthread key, TSD context, __sigaction trampoline → sys_darwin sigtramp: C. | C |
| backend/green.maxon, green_arm64.maxon | `stackSwitch` saves callee-saved registers and swaps the TEB bounds → gogo/mcall: J (Maxon's ABI keeps callee-saved registers; fixed stacks).<br>`asyncPreempt` saves every GPR and vector register → preempt_amd64.s/arm64.s: C.<br>`preemptHandler` dereferences a zero context on a foreign thread (macOS libSystem threads) → sigtrampgo returns when there is no g: D (P11).<br>No morestack: J (fixed stacks). | J / C / D |
| backend/interrupt.maxon | Signal handler stores and wakes → sigsend: C.<br>Windows ctrl handler, close event plus Sleep(INFINITE) → ctrlHandler/block: C.<br>Dump handler sets a flag: K part 3. | C / K |

### Event queue, I/O and sockets

| File | Mechanisms → Go counterpart | Verdict |
|---|---|---|
| eventqueue.maxon | Entries with sequence keys, evict/close, break dedup, per-wait deadline claims, Windows IOCP plus high-res timer and wait packet → netpoll.go pollDesc/fdseq/netpollBreak, netpoll_windows.go: C.<br>`eventForget` waits for waiters by greenYield **[v] `:140-145`** where Go's FD.Close semacquires `csema`: D (P13).<br>`askFineTimerTick` never gives the tick back → osRelax: D (P19).<br>No eventErr bit on EPOLLERR or EV_ERROR → setEventErr: D (P21).<br>`eventTimerQueue` fails silently where Go throws: D (P21).<br>One shared wait timer: J (only one thread waits). | C / D / J |
| eventio.maxon | `eventTransfer`, call → EAGAIN → wait, EINTR → internal/poll fd_unix Read/Write: C.<br>No maxRW cap, Windows `dword()` truncation, and a zero-progress write loops: D (P12). | C / D |
| windows_poll.maxon | AFD poll (wepoll protocol) vs Go's overlapped WSARecv: J (recorded; one edge-readiness model). The protocol was checked correct. | J |
| socket.maxon | connect (EINPROGRESS, SO_ERROR, getpeername), accept retry, 1 GiB cap, keepalive 15/15/9, NODELAY → net/fd_unix.go, internal/poll: C.<br>No fdMutex: J (linear ownership; `eventRelease` panics on overlap).<br>Backlog fixed at 128 **[v] `:74`** vs maxListenerBacklog (somaxconn): D (P21).<br>Deadline checked only after the first call: D (P21, low).<br>`socketResolve` is AF_INET only, first address only: D (new task, §2 end). | C / J / D |
| linux_socket.maxon | SOCK_NONBLOCK\|CLOEXEC, accept4, sendfile → sock_cloexec.go, sendfile_unix.go: C. | C |
| macos_socket.maxon | fcntl after socket/accept: J (no fork; CLOEXEC_DEFAULT spawn). sendfile: C. | J / C |
| windows_socket.maxon | ConnectEx, loopback fail-fast, TransmitFile, NO_HANDLE_INHERIT → net/fd_windows.go: C.<br>512 KiB and 256 KiB slices: J (reason in code). | C / J |
| file.maxon | Pollable kinds decided at open → os/file_unix newFile: C.<br>macOS FIFO: J (kernel issue 24164).<br>Writers list: F. Its 256-slot cap **[v] `layout_gen.maxon:814`** gives EMFILE at the 257th writable file: D (P21). | C / J / D |
| input.maxon | `osReadStdin`: C for a blocking stdin. Non-blocking stdin and the Windows console: D (P12). Colour policy: F; Windows never enables VT processing (P12). | C / D |
| httpdate.maxon | Per-processor once-a-second Date cache vs net/http per-response format: J (same output). | J |

### Memory

| File | Mechanisms → Go counterpart | Verdict |
|---|---|---|
| heap.maxon | Per-thread classes, remote-free batch, kept large runs → mcache/mcentral/mallocgc: J (recorded: frees from any thread, no collector).<br>Small-box chunks never return to the page heap, and an idle thread's batch and remote list stay stranded: D (P23).<br>Every box over 8 KiB takes the page lock, with no per-thread page cache (mpagecache) and up to ~2× waste between 8 and 16 KiB: D (P23).<br>OOM: D (P9). | J / D |
| pages.maxon | Arenas, used/dirty/released bitmaps, lowest-first search, scavenge on growth, Windows reserve/commit/decommit → mheap/mpagealloc/mgcscavenge/mem_windows: C. The dirty bitmap for zeroing is C (finer than needzero).<br>The release unit is fixed at 16 KB **[v] `pages.maxon:43-45`**, not the physical page size: D (P9).<br>Release syscalls run under the page lock and on the monitor **[v] `:186-197`**: D (P22).<br>OOM is an ordinary panic under the page lock: D (P9).<br>No arena index: D (P23).<br>`scavengeNow` is not FreeOSMemory: D (P22).<br>Retain goal of a tenth: J (recorded; no GC goal). | C / D / J |
| arrays.maxon | growslice/nextslicecap thresholds: C.<br>Capacity ignores size-class slack (roundupsize): D (P25).<br>Scalar overlapping moves: D (P25, perf). | C / D |
| bytes.maxon | memequal shape: C. `bytesStop`: A. | C / A |
| scratch.maxon | Per-thread kept scratch → sync.Pool private slot: C. | C |
| strings.maxon | concatstrings/rawstring: C. Inline strings: F. Word copy loops: P25. | C / F |
| inline.maxon | 15-byte inline strings. | A / F |
| logsinks.maxon | Whole-record mutex plus blocking bracket → log.Logger outMu, slog handler mu: C.<br>Re-entry drop: J (a re-entrant Go logger deadlocks).<br>Records never reused, with a fatal at ~1M sinks: D (P25). | C / J / D |
| cgroup.maxon | v1/v2 parse, ceil, floor 2, min(affinity) → internal/runtime/cgroup, defaultGOMAXPROCS: C.<br>Root validated on every mountinfo row before the fstype filter (nsfs rows make it `malformed`): D (P20).<br>Never re-read (sysmonUpdateGOMAXPROCS): D (P20). | C / D |
| layout_gen.maxon | Generated ABI constants; checked consistent with heap layout and sigaction offsets. | A |

### OS layer, environment and command line

| File | Mechanisms → Go counterpart | Verdict |
|---|---|---|
| os.maxon (Windows) | `fixLongPath`, MoveFileExW, readlink, getenv loop, Setenv, executable path → os/syscall windows: C.<br>Typed failures instead of Errno: J.<br>FILE_SHARE_DELETE always: J (POSIX delete-while-open contract; confirm).<br>CREATE_ALWAYS for overwrite (Go uses OPEN_ALWAYS plus truncate, issue 38225): D (P24).<br>CREATE_NEW without OPEN_REPARSE_POINT: D (P24).<br>`osDelete` has no read-only retry: D (P24).<br>Stat follows every reparse point and has no FindFirstFile fallback: D (P24).<br>Console read and write: D (P12).<br>ReadFile/WriteFile lengths go through `dword()`: D (P12).<br>QPC plus a frequency query per read vs QueryInterruptTimePrecise: D (P19).<br>GetTempPath2W not used: D (P24).<br>Empty command line gives no argument 0: D (P24).<br>`osCurrentPath` panics: D (P24). | C / J / D |
| linux.maxon | Raw syscalls, futex, `reopenStandardFds` (checkfds), `dieOfSignal`, rename/list: C.<br>Fork lock and writers list: F (stronger than Go for ETXTBSY).<br>`reservePages` maps RW with NORESERVE, commit is empty **[v] `:214-223`** vs sysReserve PROT_NONE + sysMap: D (P9).<br>madvise failure panics **[v] `:225-229`** vs Go's fallback: D (P9).<br>No vDSO **[v] comment `:350`**: D (P19).<br>Affinity mask of 128 bytes vs Go's 8 KiB: D (P20).<br>`writeFile` drops the close error: D (P12).<br>`directoryResolve` needs /proc: D (P24, low).<br>getcwd panics: D (P24).<br>Executable path keeps " (deleted)": D (P16). | C / F / D |
| macos.maxon | libSystem calls, EINTR loops, F_FULLFSYNC, clocks, getentropy: C.<br>MAP_FIXED remap on release: J (released pages must read zero).<br>FIFO poll: J.<br>No 1 GiB cap (darwin EINVAL above 2 GiB): D (P12).<br>Close error dropped: D (P12).<br>Executable path realpath'd at call time with no initCwd: D (P16). | C / J / D |
| posix.maxon | `readRetrying`, `epipecheck` equivalent, stat family, `initPreemption`: C.<br>`writeAll` returns EAGAIN and callers drop it **[v] `:67-78`**; `readStandardInput` turns any failure into end of stream **[v] `:87-93`**: D (P12).<br>`initDump`: K part 3. | C / D / K |
| environment.maxon | Unix copy at start, first occurrence wins, args from the start words → env_unix copyenv, goargs: C.<br>A full copy is published and leaked per set, with linear lookup (Go: map under RWMutex): D (P24).<br>Enumeration re-reads the live environment per index (not a snapshot): D (P24). | C / D |
| commandline.maxon | readNextArg backslash rules: C.<br>`""` inside quotes does not toggle **[v] `:84-90`**, where Go's readNextArg does (pre-2008 rule): D (P16, user question in §4).<br>Quotes are added for an embedded `"`, where Go's appendEscapeArg adds them only for space or tab: D (P16). | C / D |

### Processes and subprocesses

| File | Mechanisms → Go counterpart | Verdict |
|---|---|---|
| Process.maxon | pidfd open with a start-time identity, pidfd_send_signal/ESRCH, hostname, Windows signal by TERMINATE reopen → os/pidfd_linux.go, sys_*.go: C / J.<br>Event-queue process wait: J (recorded).<br>Descendant tracking, process list, details, namespace, trees: F.<br>`osProcessDetails`/`osProcessExitStatus` take no hold **[v] `:1168-1175`, `:838-842`**, so close can free the record under them (Go: handleTransientAcquire): D (P8).<br>`endWaits` greenYield **[v] `:703-707`**, `startsAwaited` and `memberEnded` 1 ms polls, `awaitExit` 1 s sleep loop: D (P13).<br>pidfd works only if pidfd_open works (Go's checkPidfd also probes send_signal and waitid): D (P16).<br>`confirmStopped`, macOS group-live, Windows job relist polls: J (no kernel notification; bounded). | C / J / F / D |
| subprocess.maxon | Windows STARTUPINFOEX handle list, unicode env, EscapeArg backslashes → exec_windows.go: C.<br>Program lookup searches the app dir and cwd with no ErrDot, and CreateProcessW gets NULL lpApplicationName (no PATHEXT on the spawn): D (P16).<br>POSIX lookup: an empty PATH entry becomes "/name", there is no X_OK test and no ErrDot: D (P16).<br>Exit by signal answered as 128+sig: D (P16, user-visible).<br>Copy errors swallowed (os/exec goroutineErr): D (P16).<br>`lookHold` greenYield **[v] `:728-733`**, `endClaim` and `askedForDump` sleep loops **[v] `:696-707`, `:744-753`**, `treeEnded` 1 ms job poll, `startsEntered` sleepMicros **[v] `:1258-1270`**: D (P13). | C / D |
| spawn.maxon | Handle table: F.<br>`awaitNoUsers` greenYield **[v] `:488-494`**: D (P13).<br>Last error is one process-wide word written by every spawn and wait: D (P16). | F / D |
| streaming.maxon | EPIPE on the child's stdin, status plus signal → os/exec: C.<br>`readStream` busy flag by greenYield **[v] `:90-95`** (Go: fdMutex semaphore): D (P13).<br>`subprocessWaitExit`/`PollExit` give 128+sig: D (P16). | C / D |
| linux_subprocess.maxon | forkAndExecInChild1: clone VM\|VFORK under the fork lock, signals blocked, raw syscalls only, errno pipe, reapClone, two-pass dup3: C (step order checked; differences harmless).<br>Status pipe not moved above nextfd: D (P16, low: `reopenStandardFds` keeps 0–2 open at start).<br>Unconditional rlimit restore: D (P16).<br>`treeEnded` 1 ms /proc walk for up to 5 s, though the reaper knows when it is childless: D (P13). | C / D |
| macos_subprocess.maxon | posix_spawn CLOEXEC_DEFAULT, SETSIGDEF → exec_libc2 fork: J (recorded; holds). The 1 ms group poll is J (no event exists). | J |
| linux_reaper.maxon | Subreaper, ppoll on pidfd plus signalfd: F. All waits are event waits. | F |
| macos_anchor.maxon | Group anchor, 100 ms looks: F / J (no group-empty event). | F / J |

### Profiler, debugger and trust

| File | Mechanisms → Go counterpart | Verdict |
|---|---|---|
| profile.maxon | Windows `profileSample` suspend, GetThreadContext, resume → os_windows.go profileLoop/profilem: C.<br>Mach sample and ptrace: J (out of process; a SIGPROF handler cannot run in another process).<br>`traceAwait`, `seizedLetGo`, `seizedCollectAll` poll every 1 ms: D (P26).<br>Pages: C. | C / J / D |
| debuggee.maxon | Win32 debug API, memory, context, break-in, detach → Delve native/proc_windows.go: C.<br>`debugWaitEvent(budgetMs)` is driven in 5 ms slices (`maxon-bin/debugger/host_windows.maxon:419-428`; Delve waits INFINITE on its own thread): D (P26). | C / D |
| macos_debuggee.maxon | Exception ports claim and restore, task write, icache flush → old Delve darwin native: C.<br>Timed `mach_msg` in 5 ms slices: D (P26). | C / D |
| debugstream.maxon | Reserve under lock2, payload after, commit bit → cpuprof/profBuf: J (cross-process ring). Stale comments (above). | J |
| sharedmemory.maxon | CreateFileMapping, shm_open, /dev/shm, mmap: F, with CLOEXEC as Go's OpenFile. | F |
| trust.maxon | Platform dispatch → x509 systemVerify build tags: C. | C |
| trust_roots.maxon | Lazy pool, subject index, dedupe → cert_pool.go: C.<br>First load by CAS race (the loser rebuilds and frees) instead of once.Do: D (P26, minor). | C / D |
| macos_trust.maxon | SecPolicyCreateSSL, SecTrustEvaluateWithError → root_darwin.go: C. dlopen: J (only libSystem is linked). | C / J |
| windows_trust.maxon | CertGetCertificateChain, policy only with a host → root_windows.go: C. | C |
| stdlib sampler | Windows: C. Linux/macOS stop-and-read: J. `awaitStop` 100 µs poll and `letGo`: D (P26). The first deadline is not randomised (cheaprandn): D (P26). | C / J / D |

### Hash, crypto and text

| File | Mechanisms → Go counterpart | Verdict |
|---|---|---|
| hash.maxon | Tier choice (AES+PCLMUL+SSSE3+SSE4.1), process secret → maps AlgInit: C.<br>`MAXON_HASH_*` only under `--hash-env`: F.<br>One process-wide table seed **[v] `:78-81`, `Map.maxon:522`** (Go: per-map `rand()`): already ruled and planned (Design-hashing ruling 11/11a, #108), not new.<br>Entropy: an OS call per draw, and on Windows LoadLibraryA plus GetProcAddress per draw (refcount grows), no per-M ChaCha8 (runtime/rand.go): D (P27). | C / F / D |
| hashfold.maxon, hashaes.maxon | wyhash-family fold; AES rounds. Key material is the 64-bit seed only, where Go adds 128 random bytes (§4). | A |
| aes.maxon | `probeCpu` cpuid, xgetbv, HWCAP, sysctl once → internal/cpu doinit/cpuinit: C. AES/GCM: A. | C / A |
| chacha.maxon, sha.maxon, sha1.maxon, sha512.maxon | Ciphers and digests with CPU tiers → crypto/internal/fips140. Missing AVX2 tiers are performance only. | A |
| floats.maxon | Shortest decimal by bignum. The auditor's model of the loop gives 17 digits for 46 powers of two where shortest is 16 (Ryu `ryuFtoaShortest`): D (P28). | D |
| textops.maxon | UAX#29 graphemes: F.<br>UTF-8 decode never validates continuations, overlongs or surrogates (Go DecodeRune → RuneError width 1): D (P28).<br>Multi-byte find is an O(n·m) byte loop (strings.Index: IndexByte jump plus Rabin-Karp): D (P28). | F / D |
| characters.maxon | Unvalidated decode: D (P28). | D |
| text.maxon | UTF-8↔UTF-16 with U+FFFD → unicode/utf16, syscall.UTF16FromString: C. NUL is checked per caller; every caller found is guarded. | C |
| bytesearch.maxon | Vector IndexByte, AVX2 gated on OS support → bytealg indexbyte_amd64: C. | C |
| unicode_gen.maxon, ucd.maxon, ucdtables_gen.maxon, unicode.tsv, ucd/*.txt | Generated tables from Unicode 16.0.0. Go is on 17.0.0. Regeneration was not verified. | A |
| README.md | Stale: a `svc.maxon` row (the file is service.maxon); `process.maxon` vs Process.maxon; the hashfold row is merged into bytesearch's; textops lists `stringTrimFirst`/`Last`, which do not exist; no rows for chacha, characters, sha*, ucd*, servicetable, inline, deadlock, quiesce. | doc (P29) |

---

## 2. DEPARTS, written as #678-style parts, in landing order


Parts 6–10 fix hangs, corruption, use-after-free or a wrong exit status, so they come first. I number them from 6 so they read as #678's next parts.

### Structural causes found (fix the class)

**C1. A green thread waits for another's word by `greenYield` or a sleep loop.**
- It happens at about 15 sites (P13).
- Go has one door for this: `semacquire`/`semrelease` on the word's address (sema.go `semtable`). `internal/poll` FD.Close waits on `csema` this way **[v] `fd_unix.go:95,124`**.
- Part 1 fixed the thread-level class. This is the green-level twin.

**C2. Each fatal path writes its message and then claims the exit.**
- Paths affected: panic, fatal, abort, fault, deadlock and dump.
- Go has one door: `startpanic_m` (`panicking`, `paniclk`, `freezetheworld`), then `dopanic_m`/`tracebackothers`.
- #678 part 3's dump-in-the-handler is one instance; the part 3 ruling already moves the dump to the handler.

**C3. Standard handles and files are written by raw per-call system calls with no file-kind layer.**
- Each caller does its own WriteFile or write(2).
- Go has one door: `poll.FD` with a kind (console, non-blocking, file), maxRW, and EAGAIN → wait.

**C4. Page-heap OS calls bypass Go's reserve/map/unused protocol.**
- Go's protocol is `sysReserve`/`sysMap`/`sysUnused` with `physPageSize`.

### Part 6: Status pipe and limits in the Linux clone child (low)
Folded into P16. Moved there.

### Part 7: kqueue loses a pipe writer's wake (macOS) — hang
- **Where:** `macos_green.maxon` `takeEvents` **[v] `:150-173`**.
  - `writable = filter == EVFILT_WRITE`, so EV_EOF on EVFILT_READ never readies a write waiter.
  - `kevent` failing with anything but EINTR panics.
- **Seen (reasoned):**
  - A green thread waiting to write a full pipe whose reader closes is never woken. The child-stdin writer that outlives its child hangs.
  - ETIMEDOUT (Go issue 59679) kills the program.
- **Go:** `netpoll_kqueue.go netpoll`:
  - `if ev.flags&_EV_EOF != 0 { mode += 'w' }` for `_EVFILT_READ`;
  - `if n != -_EINTR && n != -_ETIMEDOUT { throw }`;
  - EV_ERROR sets the event-error bit.
- **Fix:** copy all three, sharing one `readiedModes(filter, flags)`.
- **Test:** macOS. One green thread fills an `eventPipe` and waits to write; another closes the read end. The writer must wake with a failure.

### Part 8: A process record used without a hold — use-after-free
- **Where:** `Process.maxon` `osProcessDetails` **[v] `:1171`** and `osProcessExitStatus` **[v] `:840`** call `handleFind(remove: false)` with no `openUsersOffset` hold. The other five entries hold it.
- **Seen (reasoned):**
  - `osProcessClose` frees the record and closes the pidfd or HANDLE while `hostDetails`/`hostExitStatus` read it.
  - On Windows, `GetExitCodeProcess` then runs on a handle number that may be reused.
- **Go:** `os/exec.go` `handleTransientAcquire`/`Release` wraps every use. The last releaser closes (`processHandle.release`).
- **Fix:** one door, `heldRecord(handle) → record or 0`, used by all seven entries.
  - Make close Go's shape: close drops the table's reference, and the last holder's drop closes and frees.
  - That removes `endWaits`' spin, so P13's Process site goes away here.
- **Test:** hold `hostDetails` at a test-hold bit, close from another green thread, and assert the record is not freed until details return.

### Part 9: The page heap's OS protocol (C4) — corruption, panics and wrong exit
- **Where:**
  - `pages.maxon:43-45` `releasePages = 2` (16 KB fixed) **[v]**.
  - `linux.maxon:214-229` **[v]**: `reservePages` maps RW|NORESERVE, `commitPages` is empty, and madvise failure panics.
  - `macos.maxon:522-538`.
  - OOM: `pages.maxon:106,205,522,646,652`, as `panic` under `lock(pages)`, exit 1.
- **Seen (reasoned):**
  - On a 64 KiB-page arm64 Linux kernel, madvise of a 16 KB group either fails with EINVAL and panics, or is rounded up and zeroes live neighbours. That is silent corruption.
  - Under `vm.overcommit_memory=2` or `RLIMIT_DATA`, the first 64 MB arena is charged in full or refused.
  - madvise refused by seccomp, or on an mlocked range, panics on the monitor.
  - OOM prints as a program panic and holds the page lock through the exit hooks.
- **Go:**
  - `os_linux.go` reads AT_PAGESZ into `physPageSize`; `scavengeOne` aligns to `physPageSize/pageSize`.
  - `mem_linux.go sysReserveOS` uses PROT_NONE and `sysMapOS` mmaps FIXED RW.
  - `sysUnusedOS` falls back from MADV_FREE to DONTNEED to an mmap FIXED remap.
  - OOM is `throw("out of memory")`, printing the failing call and errno, via fatalthrow, exit 2.
- **Fix:**
  - Read the page size at start; the group unit is max(16 KB, physical page).
  - Reserve PROT_NONE and commit in `commitPages` (mprotect or mmap FIXED), called where Windows commits.
  - On madvise failure, remap; panic only if the remap fails.
  - OOM unlocks and goes through the fatal door (P10) with its errno.
- **Test:**
  - Under qemu with a 64 KiB-page kernel: free alternating groups, scavenge, and verify the live contents.
  - `ulimit -d 32768`: a program allocating 1 MB runs.
  - A seccomp EPERM on madvise: allocate and free 100 MB, idle 3 s, exit 0.
  - RLIMIT_AS: the output says "fatal error: out of memory" with the fatal code.

### Part 10: One fatal door with a traceback (C2) — wrong exit code, lost failure
- **Where:**
  - `output.maxon` `panicWith`/`panicAt`/`panicEmptySlot`/`runtimeFatal`/`runtimeAbort` **[v] `:93-172`**: several writes, then `exitProgram` → `takeExitClaim`.
  - Fault stubs `entry.maxon:635-645`, `entry_arm64.maxon:382-404`.
  - `strand.maxon` `endProcess` 217-235.
  - `deadlock.maxon:52` **[v]**: `runtimeAbort(92)` under the scheduler lock.
  - `dump.maxon:143-168`: no green-thread listing.
- **Seen (reasoned; two auditors independently):**
  - If main returns while another thread is mid-panic, main takes the claim and the process exits 0 with a cut panic line.
  - Two panics interleave their bytes.
  - A deadlock and a dump say nothing about which green threads wait, or on what.
  - A panic gives no frames.
- **Go:**
  - `panic.go startpanic_m`: `panicking.Add(1); lock(&paniclk); freezetheworld()`.
  - `proc.go main`: `if panicking.Load() != 0 { gopark(... waitReasonPanicWait ...) }`.
  - `checkdead` returns if panicking, and unlocks `sched.lock` before `fatal`.
  - `dopanic_m` → `tracebackothers` lists every goroutine with status, wait reason and stack.
- **Fix:**
  - One function, `fatalBegin(kind)`, which every fatal path calls first: it takes the exit claim (the panicking word), and for a fault it is the handler's first act.
  - `endProcess` and `checkDead` honour the word.
  - One traceback routine walks `schedAllGreensOffset` and the frame-record chain, printing `rip=` lines with `diag_base` (the fault format, so `debug --symbolize` reads it). The panic, the deadlock and the SIGQUIT dump all use it.
  - `checkDead` unlocks before reporting.
  - The dump half is #678 part 3's ruled change; land them together or 3 first.
- **Test:**
  - A hold between "panic: " and the claim, with main returning, gives the panic's code and one whole line.
  - Two concurrent panics print exactly one line.
  - The deadlock spec lists each parked green thread.
  - A panic four frames deep prints four frames.

### Part 11: Faults, exceptions and signal installation
- **Where:**
  - `entry.maxon:615-630` **[v]**: the VEH converts by code with no PC test.
  - No SetErrorMode/WerSetFlags (`git grep`, none) **[v]**.
  - `entry_linux.maxon:187-201` and `entry_arm64.maxon:289-304` install only SEGV, BUS and FPE.
  - The sigaltstack has no guard (`entry_linux.maxon:170-184`).
  - `green_arm64.maxon:299-310` `preemptHandler` loads a zero context on a foreign thread.
  - `green.maxon:899-909` `stopFinding` has no room check for the stub frame.
  - `monitor.maxon:282` gives CONTEXT_CONTROL only.
  - `interrupts.maxon:122-132` refuses SIGCHLD, SIGPIPE and RT signals, with a 32-signal limit.
- **Seen (reasoned):**
  - A first-chance AV that a system DLL's SEH would handle (IsBadReadPtr, COM, crypt32 internals) kills the program.
  - Unconverted exceptions raise a WER dialog that hangs unattended CI.
  - SIGILL, SIGTRAP, SIGABRT and SIGSYS die bare with no line.
  - A stray SIGURG on a libSystem thread faults.
  - A preemption near the guard writes into it.
  - Windows can misapply a redirect during kernel exception handling (Go #79249).
  - SIGPIPE and SIGCHLD cannot be watched.
- **Go:**
  - `signal_windows.go isgoexception` (PC in `firstmoduledata.text..etext`), `lastcontinuehandler`/`winthrow`, `preventErrorDialogs`.
  - `sigtable` and `sighandler` for every synchronous signal.
  - `sigtrampgo` returns when there is no g.
  - `preempt.go isAsyncSafePoint` `asyncPreemptStack`.
  - `os_windows.go preemptM` CONTEXT_EXCEPTION_REQUEST plus the `safe` test.
  - `sigpipe()` consults `sigsend` before dying.
- **Fix:** copy each.
- **Test:**
  - IsBadReadPtr(0x10, 4) returns 1 and the program continues.
  - `ud2` in a job with no desktop ends within 5 s.
  - `kill(self, SIGILL)` prints a line.
  - A recursion peaking just above the guard under `--fast-preemption` exits 0.
  - Watching SIGCHLD delivers.

### Part 12: One file-kind layer for standard handles and file I/O (C3)
- **Where:**
  - Windows: `output.maxon:35-40` **[v]**, `os.maxon:1185-1219,1307-1320,1351-1369`, `eventio.maxon:215-217`. No WriteConsole, ReadConsole or GetConsoleMode anywhere **[v] `git grep`**. Lengths go through `dword()`.
  - POSIX: `posix.maxon:67-93` **[v]**; `macos.maxon:152-158` has no cap.
  - `writeFile` drops the close error (`linux.maxon:704`, `macos.maxon:59`, `os.maxon:1367`).
  - A zero-progress write loops (`writeAll`, `writeAllThrough`, `writeFileHandle`).
  - EPIPE is decided by fd number (`output.maxon:53`).
- **Seen (reasoned):**
  - Non-ASCII output to a Windows console at the default code page is mojibake, and console input arrives in the OEM page.
  - A non-blocking inherited stdout drops output on EAGAIN, and stdin reads EAGAIN as EOF.
  - macOS fails above 2 GiB.
  - Windows at 4 GiB writes 0 bytes and loops forever.
  - A deferred NFS/SMB error is reported as success.
- **This confirms an earlier unconfirmed finding:** Maxon writes a Windows console with WriteFile of raw UTF-8 bytes, never WriteConsoleW, and reads it with ReadFile.
- **Go:**
  - `os/file_windows.go newFile` (GetConsoleMode → kindConsole).
  - `internal/poll/fd_windows.go writeConsole` (UTF-8 → UTF-16 with a `lastbits` carry, 16000-unit chunks) and `readConsole` (surrogate carry, Ctrl-Z).
  - Runtime prints: `os_windows.go write1` → writeConsole.
  - `os/file_unix.go newFileFromNewFile` (F_GETFL → kindNonBlock, pollable), `fd_unix.go Read/Write` (EAGAIN → waitRead/waitWrite, `maxRW = 1<<30`, `n == 0` → ErrUnexpectedEOF).
  - `epipecheck` is keyed on the `*os.File` of fd 1 or 2.
  - `WriteFile` returns the Close error.
- **Fix:**
  - One `standardHandle` record per std stream, its kind decided once: console, non-blocking pollable, or plain.
  - One write and one read routine per target, through which `write`, `osWriteStandard`, logsinks, the panic writer (console only; Go's runtime write does not retry EAGAIN) and stdin go.
  - One `mostBytesPerCall = 1 GiB` cap at the syscall wrappers.
  - Zero progress is a failure.
  - `writeFile` returns the close error.
  - Enable VT processing before emitting colour.
- **Test:**
  - ConPTY at code page 437 printing "é€𝄞" and a 100 KB line; reading back typed "é".
  - A non-blocking stdout pipe with a slow reader receives all 1 MiB; a non-blocking stdin gets later data, not EOF.
  - A 3 GiB macOS write.
  - A 4 GiB Windows write to NUL completes.

### Part 13: The green semaphore (C1)
- **Where (each [v] above):**
  - `Process.maxon:705`, `spawn.maxon:491`, `eventqueue.maxon:142`, `streaming.maxon:93`, `subprocess.maxon:731` (greenYield);
  - `interrupts.maxon:159,209` (greenYield);
  - `subprocess.maxon:699,749,1266` (sleep loops);
  - `Process.maxon:256-263,283,1707` (descendantPause/1 s sleep);
  - `linux_subprocess.maxon:577` and `subprocess.maxon:1346` (1 ms tree polls, though the reaper knows when it is childless and the job port reports ACTIVE_PROCESS_ZERO).
- **Seen:**
  - A waiter burns a processor for as long as the other side holds: an end-tree bound of up to 5 s, or a parked read forever for `readStream`.
  - The polls take about 1000 wakes per second.
- **Go:** `sema.go semacquire1`/`semrelease1` (the semtable keyed by address, a sudog per waiter), used by fdMutex and FD.Close `csema`, sync.Once and WaitGroup.
- **Fix:**
  - Copy the semtable: `greenSemAcquire(addr)`/`greenSemRelease(addr)`. mutex.maxon's per-mutex queue becomes a client of it.
  - Every site above is rewritten onto it: a users count releases at zero, a busy flag is a sema, a one-time make is a once.
  - Linux `treeEnded` waits for a reaper "childless" record on the relay entry.
  - Windows associates the outer job with the port and waits for ACTIVE_PROCESS_ZERO.
  - For a thread without a processor (`startsEntered`), use part 1's note.
  - Bounded host polls with no kernel event stay (JUSTIFIED list).
- **Test:**
  - Two green threads reading one quiet stream: the second uses no CPU.
  - An end-tree holder plus a concurrent close: process CPU about 0 over 200 ms.
  - Ending 50 grandchildren: the waiter's CPU about 0.

### Part 14: The scheduler's wake protocol (part 2's follow-ups)
**LANDED 98aa0314** ([[Design-scheduler-wakes-and-threads]]). The masks of idle processors are not copied: see section 3.
- **Where:**
  - `sched.maxon:394-399, 594-625, 727-756, 956-995`: no `needspinning`, and `injectGreenList` has no trailing `wakeProc`.
  - `:696-699`: the first readied green thread is put at the tail.
  - `mutex.maxon:121-127`: no goyield after the starvation handoff.
  - `:144`: `canSpin` has no ncpu≤1 test.
  - `stealWork`: no idlepMask and no stealOrder.
- **Seen (reasoned):**
  - A narrow lost wake: work waits for a slice end (10 ms) while a processor idles.
  - The completed entry runs last.
  - A starving mutex waiter still waits a full slice.
- **Go:**
  - `pidlegetSpinning` sets needspinning; `findRunnable` turns a non-spinning M into a spinning one; `injectglist` ends with `wakep()`.
  - `findRunnable` returns `list.pop()` before injecting the rest.
  - `semrelease1` with handoff, then `goyield`.
  - `sync_runtime_canSpin`.
  - `stealOrder`, `idlepMask`.
- **Fix:** copy each.
- **Test:**
  - Extend `lostWakeHold` with a bit holding M2 between its spin test and its idle.
  - Eight events complete in order.
  - `MAXON_MAX_PROCS=1` starvation ordering.

### Part 15: Thread lifecycle
**LANDED 98aa0314** ([[Design-scheduler-wakes-and-threads]]). A context is kept and taken again rather than freed: the list of threads is walked without a lock, and there is no collector.
- **Where:**
  - `green.maxon:567,663-669`: a pinned thread returns to the pool after its green thread exits pinned.
  - `sched.maxon:1774-1796`: no thread limit and no template thread.
  - `:1562,1582,1566-1589`: wait and wake results dropped.
- **Go:**
  - `gdestroy` kills a still-locked M (`mexit`); `newm` goes through `templateThread` from a locked M.
  - `checkmcount` gives "thread exhaustion" at 10000 (`SetMaxThreads`).
  - `os_windows.go semasleep`/`semawakeup` throw on failure. Darwin drops those results.
- **Fix:**
  - A thread exit path (decrement machines, unlink, free the context); retire a pinned thread.
  - A template thread for creation from a pinned thread.
  - A limit fatal through P10.
  - `lockFatal` on a failed wait or wake.
- **Test:**
  - Pin, unshare through FFI, finish pinned; no other green thread sees the state.
  - 20000 blocked calls give "thread exhaustion".
  - A closed event handle gives a fatal, not a hang.

### Part 16: Process start and identity
**LANDED e0637b62** (the last of eleven commits; the items marked D (P16) in the table are done). What stays different from Go is in section 3.
- **Where:**
  - `subprocess.maxon` `resolveProgram` POSIX 2096-2117 and Windows 1846-1901, and `createChild` 1240 (NULL lpApplicationName).
  - `commandline.maxon:84-90,111-156` **[v]**.
  - `ulimit.maxon:63-65` **[v]**.
  - `spawn.maxon:526,1017` (one process-wide last error).
  - `subprocess.maxon` `exitCodeOf` 1926 and streaming 430/452 (128+sig).
  - `streamReaderMain`/`inputWriterMain` 804-853 (copy errors swallowed).
  - `linux_subprocess.maxon:110` (status pipe not moved up).
  - `Process.maxon` `pidfdMissing` 2969 (no send_signal probe).
  - `linux.maxon:267` (" (deleted)") and `macos.maxon:542` (no initCwd).
- **Go:**
  - `os/exec/lp_unix.go` ("" → ".", X_OK via Eaccess, ErrDot).
  - `lp_windows.go` (cwd → ErrDot, PATHEXT, resolved path passed as argv0/appname).
  - `syscall/exec_windows.go appendEscapeArg` (quotes only for space or tab).
  - `readNextArg` (pre-2008 `""` rule).
  - `exec_linux.go` conditional rlimit restore; the pipe `< nextfd` → dup3 above.
  - Errors returned to the caller; `ProcessState.ExitCode` is -1 for a signal.
  - `os/exec` goroutineErr; `pidfd_linux.go checkPidfd`.
  - `executable_procfs.go` TrimSuffix; `executable_darwin.go` initCwd.
- **Fix:** copy each. The status pipe goes through `aboveStreams`, as the reaper's fds already do.
- **Test (one per item):** PATH ":/usr/bin" plus an executable ./tool gives ErrDot; a non-executable earlier PATH entry is skipped; cwd foo.exe gives ErrDot; `bar.cmd` is found by PATHEXT; `quoteArgument("a\"b") == a\"b`; prlimit from outside is kept in the child; two racing failed spawns each read their own error; `kill -9 $$` differs from `exit 137`; a seccomp ENOSYS on pidfd_send_signal falls back; a self-deleting binary's path has no suffix.
- **Note:** exit-by-signal reporting and the ErrDot refusal change released behaviour, so each owes a RELEASE_NOTES entry. The doubled-quote rule needs the §4 answer.

### Part 17: Timers and service wakes
- **Where:**
  - `timers.maxon` `lockForArm` 183-195 and `greenTimerArm` 201-224: no cleanHead.
  - `service.maxon` 753-758, 1100-1159 and servicetable 293: the watch list is global under `schedLockOffset`, O(W) per completion.
  - `unmuteFrom` 1525-1562: per-entry lock, put and wake.
- **Go:**
  - `time.go maybeAdd` → `cleanHead`.
  - Waiters live on their object (hchan queues, notifyList), never under sched.lock.
  - `injectglist`'s one `globrunqputbatch`.
- **Fix:**
  - cleanHead under the heap lock.
  - A watch list per service under its own lock2.
  - Unmute through `injectGreenList`.
- **Test:**
  - 200k arm/cancel with no park keeps the heap count ≤2.
  - Completion cost is independent of 20k watches.
  - Unmuting 64 takes one lock hold.

### Part 18: Waiting for a child without pidfd
- **Where:** `linux_green.maxon` processWatch 215-226 panics on ENOSYS.
- **Go:** `os/exec_unix.go wait`: without a pidfd, `pidWait` (a thread blocked in wait4).
- **Fix:** the fallback waits for a blocked wait4 in the blocking bracket.
  - The recorded justification ("no thread per wait") holds only where pidfd exists.
  - It does not hold for a kernel or container where pidfd_open is refused.
- **Test:** seccomp ENOSYS on pidfd_open; a child is waited for and reaped.

### Part 19: Clocks and the timer tick
- **Where:**
  - `linux.maxon:296-378`: raw clock_gettime (the comment says "no vDSO path yet") **[v]**.
  - `os.maxon:840-861`: QPC plus a frequency query per read.
  - `eventqueue.maxon:984-992`: the 1 ms tick is never released.
- **Go:**
  - `vdso_linux.go` AT_SYSINFO_EHDR → `__vdso_clock_gettime`.
  - `sys_windows_amd64.s nanotime` → QueryInterruptTimePrecise.
  - `os_windows.go osRelax` from sysmon when idle.
- **Fix:** copy each. osRelax joins #678 part 3's idle sleep.
- **Test:** 10^6 reads make fewer than 10 syscalls; an idle program without hi-res timers releases timeBeginPeriod.

### Part 20: Processor count follows the cgroup (Go 1.25 procresize)
- **Where:**
  - `cgroup.maxon:215-217`: root validated before the fstype filter.
  - Read once (`linux.maxon:1103`, `sched.maxon:1734`).
  - Affinity mask of 128 bytes (`linux.maxon:164`).
- **Go:**
  - `cgroup.go parseCPUMount` ("Only validate root for cgroup mounts").
  - `sysmonUpdateGOMAXPROCS` once a second → `procresize` (skipped under an explicit GOMAXPROCS).
  - `getCPUCount` with 64Ki CPUs.
- **Fix:**
  - The mountinfo order and the 8 KiB mask are small and can land alone first.
  - Then procresize: size the processor array for affinity; the active count is a word; retire processors at a stop point, moving their run queues and timers (Go `timers.take`). Skip it when `MAXON_MAX_PROCS` is set.
- **Test:**
  - An nsfs row before the cgroup2 row.
  - cpu.max 2→4 is seen within 2 s.

### Part 21: Network details
- **Where:**
  - `socket.maxon:74` backlog of 128 **[v]**.
  - Deadline checked after the call (390-425).
  - No eventErr on EPOLLERR or EV_ERROR.
  - Writer slots fixed at 256 **[v]**.
  - `eventTimerQueue` fails silently.
- **Go:**
  - `sock_linux.go maxListenerBacklog`/`sock_bsd.go`/SOMAXCONN.
  - `prepareRead` → `netpollcheckerr`.
  - `netpoll.go setEventErr`.
  - Throw on a timer-set failure.
- **Fix:** copy each. The writers list becomes an fd-indexed bitmap sized from RLIMIT_NOFILE.
- **Test:** `ss -ltn` shows somaxconn; an expired deadline with data pending reports `timedOut`; 300 files open for writing at once.

### Part 22: The scavenger runs off the lock and off the monitor; scavenge() is FreeOSMemory; free-list batching
- **Where:**
  - `pages.maxon` `pagesTick` 186-197 **[v]**, `scavengeNow` 317 (aged: a first call can return 0), `releaseForGrowth` 287, `commitPages` under the lock.
  - Monitor `:101`.
  - `green.maxon:735-822` free lists on the scheduler lock.
- **Go:**
  - `mgcscavenge.go scavengeOne` (mark allocated, unlock, `sysUnused` in 64 KiB quanta, relock), paced by a bgscavenge goroutine (sysmon only wakes it).
  - `runtime_debug_freeOSMemory` → `scavengeAll`.
  - `gfget`/`gfput` batches of 32 under `sched.gFree.lock`.
- **Fix:** copy each.
- **Test:**
  - The max latency of another thread's 8 KB allocation stays under a few ms during a 4 GB release.
  - One `scavenge()` after freeing 64 MB returns at least 60 MB.

### Part 23: Small-box pages return; a page cache for runs; an arena index
- **Where:**
  - `heap.maxon` `newChunk` 678, `allocFresh` 661 and `releaseKept` 824: small slots never leave the thread or class, and an idle thread's batch and remote list stay stranded.
  - `allocLarge` 738: every box over 8 KiB takes the page lock.
  - `pages.maxon arenaOf` 509: a linear walk.
- **Seen:** allocate 1 GB of 64-byte boxes and free them, and about 1 GB stays resident forever, usable only by that thread and class.
- **Go:**
  - Free spans return to the page heap (`freeSpan`); `mcache.releaseAll`.
  - `mpagecache.go` (a per-P page cache below 16 pages).
  - `arenaIndex` gives O(1) lookup.
- **This departure is not justified by "no GC":** mimalloc and snmalloc, which the code cites, have no GC and still return empty pages.
- **Fix:** a live count per page run so an all-free run returns, plus a flush and drain in `releaseKept`; a per-thread page cache filled in bulk; an address→arena table.
- **Test:** allocate and free 2M 64 B boxes, scavenge twice, and resident memory drops below the retain goal; 8 threads × 12 KB boxes make far fewer than one lock acquisition per box.

### Part 24: Windows file semantics, environment, directories
- **Where:** `os.maxon`:
  - `openFileBytes`/`writeFile` CREATE_ALWAYS (1105, 1351);
  - `openToCreate` has no OPEN_REPARSE_POINT (1110);
  - `osDelete` 1546;
  - `objectInformation` 1634-1670;
  - `osArgs` empty line 684;
  - `osTemporaryPath` 814-833;
  - `osCurrentPath` panic (all three OSes);
  - `environment.maxon` `publishEnvironment` 224-269 (a leaked copy per set) and enumeration 21-27/290-347;
  - `linux.maxon directoryResolve` 776-800.
- **Go:**
  - `syscall_windows.go Open` (OPEN_ALWAYS plus truncate, issue 38225; O_EXCL → OPEN_REPARSE_POINT).
  - `os/file_windows.go Remove` (clear READONLY and retry).
  - `stat_windows.go` (open the reparse point first, follow only name surrogates, a FindFirstFile fallback on a sharing violation).
  - `exec_windows.go` (empty line → Executable()).
  - `useGetTempPath2`.
  - `Getwd` returns an error.
  - `env_unix.go` (map plus RWMutex, replace in place; Environ is a snapshot).
  - `EvalSymlinks` walk.
- **Fix:** copy each.
  - GetTempPath2W is found at run time with `libraryFunction`, as `timeBeginPeriod` already is. The stated reason ("an import is bound at load") does not bind.
- **Test (one per item):**
  - Overwrite a hidden file.
  - Create through a dangling link fails with exists.
  - Delete a read-only file.
  - Stat an app execution alias and pagefile.sys.
  - A NULL command line gives one argument.
  - A SYSTEM temp path.
  - Deleting the cwd gives an error.
  - 1M sets keep the heap flat.
  - A concurrent unset never shortens a snapshot.

### Part 25: Collections and log sinks
- **Where:**
  - `arrays.maxon collectionMove` 294-312: capacity ignores the size-class slack.
  - `copyBackward`, `copyForward` and `zeroRange` are scalar and unchunked.
  - `logsinks.maxon` 25-31, 141: records are never reused; fatal at about 1M.
- **Go:**
  - `growslice` roundupsize.
  - `memmove`; `memclrNoHeapPointersChunked`.
  - Loggers are collected.
- **Fix:**
  - Capacity comes from `boxCapacity`.
  - `zeroRange` goes through `fillWords`, chunked at 256 KB with a preemption point.
  - Reuse ended sink indices with the generation already stepped.
- **Test:**
  - Capacity after growing to 833 elements equals slot/8.
  - 1.1M root-file sinks exit 0.

### Part 26: Blocking waits in the tracer and debugger; once-loaded roots

**LANDED 3e3aa58d** (#991, the last of nineteen landings; the items marked D (P26) in the table are done). Waits by a look that stay, none shown to cost: the 1 ms look of the Linux host at a detach, the profiler's `tracePause`, `Subprocess.statusBy`, `endedByDeadline`, and the retry sleeps in SharedMemory, Sampler and `foreign.maxon`.
- **Where:**
  - `profile.maxon` `traceAwait` 296-315, `seizedLetGo` 966-978, `seizedCollectAll` 1007.
  - `Sampler.maxon` `awaitStop` 1294-1313 and `letGo` 1276.
  - `maxon-bin/debugger/host_windows.maxon:419-428` and `host_macos.maxon:307-318` (5 ms slices).
  - `SampleTimer.create` 1653 has no random first deadline.
  - `trust_roots.maxon:70-77` CAS race.
- **Go:**
  - Delve `trapWait` blocks in wait4/`waitid`, with `waitForDebugEvent(INFINITE)` on its own locked thread and an interrupt from another thread.
  - `os_linux.go` `cheaprandn(1e9/hz)` first tick.
  - `root.go once.Do(initSystemRoots)`.
- **Fix:**
  - `waitid(WSTOPPED|__WALL|WNOWAIT)` in the bracket, with the 10 s bound by a signal-interrupted wait.
  - The debug-event wait on a pinned green thread that delivers to the session; the pump stays free.
  - A random first deadline.
  - The roots' first load under `lock`.
- **Test:**
  - A stop is seen in under 200 µs.
  - About 0 tracer wakes over 1 s of a running debuggee.
  - One debugWaitEvent call over a 2 s silent run.
  - N concurrent first TLS connections make one bundle read.

### Part 27: The runtime's random source (Go's per-M ChaCha8)
- **Where:**
  - `hash.maxon:243-287`: Linux getrandom per draw.
  - Windows `LoadLibraryA("bcryptprimitives.dll")` plus GetProcAddress per draw, never freed.
  - Failure panics.
- **Go:**
  - `runtime/rand.go`: `startupRand` (AT_RANDOM) or `readRandom` once, then a per-M `chacha8rand`.
  - `ProcessPrng` resolved at osinit.
  - `readTimeRandom` fallback.
- **Fix:** copy it, sharing `chacha.maxon`'s core. The failure policy (Go degrades; Maxon panics) is a choice to record.
- **Test:** 1000 `HashSeed.random()` calls make at most one getrandom, and at most one LoadLibraryA.

### Part 28: Text correctness
- **Where:**
  - `floats.maxon:315-328`: the shortest-digit search misses the round-up neighbour at powers of two. The compiler copy `maxon-bin/ast/floats.maxon` is said to be the same, not read.
  - `textops.maxon:71-83,351-365` and `characters.maxon:103-119`: unvalidated UTF-8 decode, where `text.maxon:103-130` validates as Go.
  - `textops.maxon:514-566`: O(n·m) find.
- **Go:**
  - `strconv/ftoaryu.go ryuFtoaShortest`.
  - `utf8.DecodeRune` (RuneError, width 1).
  - `strings.Index` (IndexByte jump, Rabin-Karp after a fail count) and `LastIndex`.
- **Fix:** one decoder (`utf8SequenceWidth`) for all three files; Ryu, or a two-neighbour test, in both float printers; an IndexByte jump plus Rabin-Karp.
- **Test:**
  - 2^-1017 prints 16 digits (all 46 powers).
  - `"\xE0ab"` has 3 code points.
  - A 200k/1k adversarial find stays linear.

### Part 29: Documents that describe a different runtime
- `runtime/README.md` rows (above).
- `specs/slab-allocator.md` describes `SlabRuntime.maxon` spans/mcentral, which no longer exist.
- `docs/internals/memory-allocator.md` omits that small boxes are never returned (until P23).
- `.claude/planner/inspirations.md` "Profiler | Go | per-thread SIGPROF" is wrong. There is no SIGPROF, setitimer or timer_create anywhere. The sampler is out of process: Windows copies `profileLoop`; Linux and macOS stop and read by ptrace and Mach.
- Land each with the part that touches its subject; README rows in the next runtime commit.

### New task, not a defect fix: name resolution
`socket.maxon:832-855` resolves AF_INET only, first result only. `stdlib/net/net/resolver.maxon` is TCP-only DNS with no AAAA, no search or ndots. Go has `net/lookup.go`, `dnsclient_unix.go` (UDP then TCP, A plus AAAA, search) and dialParallel. This is feature-scale: a new task in its own area (`stdlib/net`, `runtime/socket.maxon`).

---

## 3. JUSTIFIED differences, for Design-Runtime

From parts 14 and 15 (98aa0314):
- No `idlepMask`: it would save cost alone, and it is a shared line written at every idling.
- The ask of a slice is posted to the processor, where Go asks `mp.curg` alone, since a green thread here can inherit the slice of the one before it.
- `takeInHand` waits in laps for the system, often as the only party left.
- The row on the inherited signal mask holds only for a creator that no green thread is or was pinned to; a pinned one's threads come from the template thread.

The recorded rows still hold:
- **Timer steal on every search.** The comment holds: `stealWork` has no timer step and `findRunnable` returns before it. The cost: every search reads every processor's two timer words, where Go reads only timerpMask on the last round. That could be tightened.
- **AFD poll.** Checked against wepoll/libuv.
- **Child wait in the event queue.** Holds where pidfd exists; P18 covers where it does not.
- **macOS posix_spawn with CLOEXEC_DEFAULT plus SETSIGDEF.**
- **Process trees and jobs.**
- **Async-only preemption.** Fixed stacks have no prologue. The comment admits about one ask in ten is lost to runtime code.
- **Per-thread heap cache.**
- **Scavenger goal of a tenth.** This covers the goal only, not where the work runs (P22).
- **Fixed stacks with a guard page.**

Add these rows:
- Permit-based park/ready instead of gopark's commit callback: lock-free word waiters cannot run an unlock callback. A stray second ready becomes a permit where Go throws.
- The stack switch saves callee-saved registers and the Windows TEB bounds: Maxon's ABI keeps callee-saved registers, and `requireSwitchLayout` enforces it.
- New threads inherit the creator's mask instead of blocking around clone: the handlers read no thread state, and the monitor signals only after identity is set.
- Empty sa_mask: the interrupt handler is stateless and the fault handler exits.
- SIGPIPE set to SIG_IGN plus an explicit epipecheck: same observable result. Children get the default back.
- macOS `_exit` instead of libc `exit`: no atexit work exists.
- macOS child keeps the raised RLIMIT_NOFILE: posix_spawn has no rlimit attribute.
- No fdMutex, and no wake-on-close for socket and file readers: the library's records are linear. `eventRelease` panics on an overlap.
- One shared Windows wait timer: only the thread that took the event queue waits.
- macOS FIFO read by non-blocking read plus a bounded poll: kernel issue 24164.
- cloexec after socket/accept/pipe on macOS: no fork.
- Windows 512 KiB send slices and 256 KiB TransmitFile slices: a non-blocking send takes any size whole; a mid-slice cancel resets.
- Dirty bitmap instead of needzero, and macOS MAP_FIXED remap on release: released pages must read zero, and MADV_FREE_REUSABLE does not zero.
- Linux MADV_DONTNEED and no huge pages: as Go's defaults.
- Service-table type stability, a QSBR grace period, the frozen shared count: no collector.
- The MCS cown queue and Pony-order unmute: Verona and Pony semantics.
- Sampler stop-and-read by ptrace and Mach on Linux and macOS: the target is another process, so no SIGPROF handler can run there. Windows copies profileLoop.
- dlopen for Security and CoreFoundation: the program links only libSystem.
- Debug-stream reserve/commit with a header drop count, and no reader wake: the ring is cross-process.
- Logger re-entry drop: a re-entrant Go logger would deadlock.
- Fork lock with a writers list and `closeWriters`: stronger than Go for ETXTBSY. Futex waits.
- FILE_SHARE_DELETE on every Windows open: the POSIX delete-while-open contract, which the maintainer should confirm.
- Bounded polls with no kernel event (`confirmStopped`, macOS group-live and anchor looks, Windows job relist for unopenable members, macOS `treeEnded`): no notification exists.
- `MAXON_HASH_SEED`/`TIER` only under `--hash-env`: a test feature, stricter than GODEBUG.
- Timers' in-flight/cancelled marks in place of Go's isSending/seq: there are no channels.
- Processors never destroyed: there is no procresize today (P20 changes this).

Kept different by part 16:
- Windows quotes an argument that holds a `"` and no space or tab, where Go's `appendEscapeArg` does not. A child that reads its line by the C runtime or `CommandLineToArgvW` gets the same argument, and for cmd.exe and batch files neither text is safe.
- The status pipe of a Linux start is not moved above the child's descriptors, as Go moves it: 0 to 2 are always held (`reopenStandardFds`, before the scheduler), and no API closes them.

Correct "Faithful":
- The thread park, the green mutex (apart from P14) and the runnext backoff were re-read and agree.
- Timers agree apart from cleanHead (P17).
- The macOS signal wake agrees.

---

## 4. Could not determine, and questions for the user

### Rulings on the questions

1. **Fatal exit codes and text: copy Go.** A panic, a fatal error and a deadlock exit with 2. A deadlock says Go's "all goroutines are asleep - deadlock!" (in Maxon's words for green threads), with Go's listing (P10). It breaks released programs and owes a RELEASE_NOTES entry; the pinned exit-92 test and `docs/DIFFERENCES.md` change with it.
2. **A doubled quote inside a quoted Windows argument: keep the modern rule** (CommandLineToArgvW). It is a justified difference: it matches what other Windows programs write.
3. **Exit by signal: copy Go.** A signalled end is its own outcome carrying the signal, distinct from an exit code (Go's -1 plus the signal), in place of 128+signal. It owes a RELEASE_NOTES entry.

### Not determined

- **Go sources missing from the checkout:**
  - `sync/mutex.go` (the green mutex was compared with `sema.go`; P14's goyield rests on `sema.go`, which was read);
  - `internal/coverage/cfile` (whether Go reports a failed counter write);
  - `os/file.go` WriteFile and `path/filepath` EvalSymlinks (stated from Go's documented behaviour);
  - Delve's removed darwin native backend.
- **Not reproduced (every Seen is reasoned):**
  - P9 depends on a 64 KiB-page arm64 Linux host being a supported target. I assumed it is, from "arm64 Linux" in the target list; not checked.
  - The P16 status-pipe item and the fd-number EPIPE item are reachable only if fd 0–2 are closed after start. `reopenStandardFds` (`linux.maxon:241-252`) reopens them at start, and I did not find an API that closes them. Low severity, unconfirmed.
- **ftoa:** P28's 46 powers come from the auditor's Python model of the loop, not from running Maxon. Whether `maxon-bin/ast/floats.maxon` shares the flaw was not read.
- **Hash key material:** the hash tiers use public round keys and multipliers with a 64-bit secret, where Go uses 128 random bytes. No seed-independent collision was found, and none was proved absent. Design-hashing's planned work (#108 and following) is the home for this.
- **Windows trust:** whether crypt32 accepts `CERT_CHAIN_PARA.cbSize = 32` (`windows_trust.maxon:78`) against Go's full size.
- **Windows console without VT processing:** whether legacy conhost shows the ANSI escapes Maxon emits. Maxon never calls SetConsoleMode.
- **Environment block on Windows:** where the child's block is built and deduplicated (Go: `createEnvBlock`/`dedupEnv`, last wins). It is in stdlib, not read.
- **Unicode tables:** whether `tools/gen/unicode` reproduces the committed tables for 16.0.0. Go is on 17.0.0.
- **Sampler:** how the caller turns the CPU delta into a kept sample (outside the slices). This decides whether the Linux/macOS sampler is per CPU period, as the inspirations row claims, or a wall tick with a running filter.

### Verification
- I re-read every **[v]** item in the export.
- The other items come from the auditors' reports and are cited to file:line, but I did not re-read them.
- Each auditor read both sides in full for its slice.
