# The program takes its own CPU samples, as Go's programs do

STATUS: APPROVED 2026-12-25, nothing landed
REV: 2

Issue: [#740](https://github.com/maxon-lang/maxon/issues/740). Paths are from the repository's root; Go's are under `src/runtime` of Go 1.27.4.
Marks: **[ran]** measured, **[read]** code or docs, **[assumed]** not checked.

**Ruling.** The CPU profiler uses the same algorithm as Go 1.27's: a CPU timer for each thread with `setitimer` beside it on Linux, a loop that suspends threads on Windows, SIGPROF, 100 samples a second, 64 frames, one buffer. Maxon differs only where a fact of its runtime forces it, and this page lists each place with its fact. A better figure in a probe is not such a fact, with one exception that the maintainer decided on 2026-12-25: on macOS a sampling thread takes the place of `setitimer`, whose samples are wrong there ("macOS", in part 1). This replaces the sampler of #417, which looks at the program from outside.

**Why.** The sampler of today learns that a thread ran only by waking up itself. Here the program samples itself, with one record format and one report.

**Decided by the maintainer:**

1. It replaces the external sampler of `maxon profile run` once it works on every host, and it is in every program, dormant.
2. It follows Go.
3. `MAXON_CPU_PROFILE=<rate>:<path>`, obeyed by every program, is how `maxon profile run` turns it on.
4. `CpuProfile.start(path)` and `CpuProfile.stop()`, always 100 a second. `start` throws if a profile runs, the file exists or the system has no profiler.
5. `maxon profile report <exe> --data=<file>` reads a saved profile, a `.mxcpu` file.
6. `--rate=` stays, from 1 to 1000.
7. The public `Sampler` library goes, with a release note.
8. The limits of the cost while off, in part 1. Past any of them the question goes back to the maintainer.

Task 1 can start once #1001 is on main; tasks 2 to 6 wait for #993.

## 1. The design

### When a sample is due, and who takes it [read]

| System | What Maxon does, as Go does |
|---|---|
| **Linux** | Each thread has its own timer on its CPU clock: `timer_create`, SIGPROF sent to that thread, first expiry at a random point of the period (`os_linux.go:638-706`). A process-wide `setitimer` runs beside them for threads without a timer. |
| **macOS** | **Not Go's method.** One thread ticks at the period, and at each tick sends SIGPROF by `pthread_kill` to every thread that is not asleep in the runtime. The signal's handler takes the sample. See "macOS" below. |
| **Windows** | One thread at highest priority waits on a periodic timer, high-resolution where the system has one, with a period in whole milliseconds. At each tick it suspends, reads, walks and resumes every thread that is not asleep in the runtime (`os_windows.go:1101-1177`). |
| **wasm32-wasi** | No profiler, as Go. `profile run` refuses as today; the API throws "unsupported". |

- **No double counting on Linux** (`validSIGPROF`, `os_linux.go:591`): a thread with its own timer takes only that timer's signals. One without takes only `setitimer`'s. A signal from any other source counts.
- **One signal, one sample.** Go ignores the kernel's count of missed expiries, and so do we.
- **Threads starting and ending:** a thread turns profiling on when the scheduler next runs a green thread on it and finds the rate changed (`proc.go:3386`). Until then its signals are dropped, so the monitor and other helper threads are never counted.
- **Start and stop** (`proc.go:5919`): the caller first turns off its own profiling, takes the profile's spin word, sets the process timer and rate, publishes the rate for other threads, then turns itself back on. Stop does the same with rate 0, closes the buffer and waits until the writer has finished.
- **Rate:** 100 a second.

### Buffer, walk and what is charged [read]
- One buffer of 1 MiB, about 1,900 full samples, written under a spin word with all signals blocked. A full buffer drops samples and counts them; the count becomes a "lost samples" row.
- At most 64 frames, no allocation, no lock that the stopped code may hold.
- A thread stopped inside a system library or a vDSO call is walked from the place in the program that made the call (`sigprof`, `proc.go:5799`).
- If no walk is possible, the sample is charged to the address plus "system" or "external code".
- A thread the runtime did not make records only its address, in a side buffer of 1,000 words that the next runtime thread empties.
- A sample stands for one period. The report's total is samples times period, as in `go tool pprof`.
- Green threads and services are named from the bottom of the stack.

### SIGPROF
Go's `os/signal` accepts a watch of SIGPROF but does nothing for it (`sigenable`, `signal_unix.go:188-199`), so the program never sees one. In Maxon the question does not arise: the library's `Signal` has no such member (`stdlib/system/process/Signal.maxon`). Only the runtime's table names it as one that may be watched. SIGPROF becomes the runtime's own there (`own` in `abi.tsv:2804`), which no released program can notice.

As in Go's library builds, the handler is installed at the first start. After a stop it stays, because a late signal would otherwise kill the program.

### Where Maxon differs from Go, and the fact that forces it

| Difference | Fact in Maxon |
|---|---|
| Walk by frame pointers, not function tables | The program carries no unwind tables. So Windows must also read the integer registers, where the frame pointer is. |
| The caller of a function that has no frame record at the stop is found by the map of the code | A leaf keeps no record, and neither does any function in its first and last instructions. The sampler writes the right caller itself and the report guesses nothing. In a function's first and last instructions the instruction at the stop tells where the return is. A leaf of program code is told by rows of its own in the map, which the link writes only where live code names the sampler: a row covers a run of neighbouring functions, and preemption, which never asks for the return of program code, needs no such row. Refused: a frame record in every leaf, which every call of one would pay for. |
| Inlined calls and names are added at report time | They are in the sidecar, not the program. The 64 frames are therefore physical ones. |
| No label with each sample | Maxon has no goroutine labels. |
| The walk takes its bounds from the running stack's record | Growing stacks have no guard pages. The stopped thread is the only one that moves its stack. If the stack pointer is outside the record, only the address is kept. |
| Windows takes the exit claim before it suspends, and skips the thread if it cannot | A process must not exit with a thread suspended. This claim is how the runtime prevents that, and closes thread handles (`monitor.maxon:490`, `:685`). It also makes Go's handle copy unnecessary. |
| A thread's Linux timer is deleted when the thread ends | Go leaves it. Maxon uses a thread's record again, so the next thread would look as if it had a timer. |
| The writer is a runtime thread, not a green thread, and writes raw records | It must not hide a deadlock from the deadlock check, and one-thread programs have no green threads. |
| The writer looks every 100 ms on all systems (Go only on macOS) | `profile run --timeout` kills the program, and its samples must already be in the file. |
| The exit door stops a running profile | Go loses it if the program does not stop it; `profile run` samples programs that know nothing of it. |
| The preemption, dump and interrupt handlers must block SIGPROF too | Go blocks all signals in every handler. Ours block only SIGQUIT (`posix.maxon:315`), and all share one signal stack. |

Helper processes (reaper, foreign worker) never start a profile. A C library runs in its own process, so its CPU is not counted, and the report says so. The debugger must pass SIGPROF through silently, as it does SIGURG.

### macOS

`setitimer(ITIMER_PROF)` delivers its signal to whichever thread next enters the system, so work is charged to the wait or the system call that follows it. A plain C program shows it, so it is macOS's fault and not Go's (golang/go#57722). Measured on macOS 27.3, arm64, 8 processors, 100 samples a second, one working thread, two runs idle and one beside 16 busy loops; 20% is true:

| Bursts of 1 and 4 ms | `setitimer` | sampling thread |
|---|---|---|
| Idle | 1.3%, 1.2% | 22.0%, 20.3% |
| Beside 16 busy loops | 9.4% | 21.1% |
| Samples in the sleep, idle | 926 of 1079, 876 of 1118 | none |
| Short system calls, 17% true with the thread, 21% with `setitimer` | 67.5%, 63.8% | 17.7%, 16.9% |

Both methods are right with bursts of 100 and 400 ms. The ticks of the thread came 3 to 5 us late in the median, and none was missed. Java's profiler samples macOS from a thread in the same way.

**Not measured:** more than one working thread, and other versions of macOS. Task 2 measures the first before it lands. The probe's thread had macOS's real-time policy, which needs no privilege.

**Tried and refuted, as a sign that a thread is asleep:** the place that a call into the system leaves in the thread's record, since a sleep nested in a call on the worker's stack does not show there and a take of events that does not wait reads as a sleep.
The kernel's word alone (`thread_info`) is refuted too: a woken thread that has no processor yet reads as running, which put 39% of the samples in the sleep beside 16 busy loops. So each sleep of the runtime has its mark, two plain stores, and the kernel is asked only about a thread in any other call.

### Cost while off
The awake mark goes on Linux and macOS. On Windows it stays, because Go has it: `mp.blocked`, set around each sleep. It is two plain stores beside a system call; no existing word tells it ("macOS", above).

What remains off: one environment read at start, one comparison each time a green thread is run, those stores on Windows, and code size. The buffer, thread, timers and handler exist only once a profile starts.

| Measure, against the parent commit, on all four targets | Back to the maintainer above |
|---|---|
| Instructions: hello world, channel ping-pong, self-compile | 0.1% (ping-pong 0.5%) |
| Text size: hello world with and without the scheduler; the compiler | 6 KB; 0.1% of the compiler |
| Start time: 1,000 starts, alternating | anything outside the noise |

## 2. Faults of Go that we take with it

**Go's own profiler** ran on a program that does 1 unit of work in `first`, sleeps, does 4 units in `second`, and sleeps. The true share of `first` is 20% by construction. **[ran]**, at 100 a second:

| | Windows idle | Windows crowded | Linux idle | Linux crowded |
|---|---|---|---|---|
| Bursts of about 1 and 4 ms | 20.5, 20.4% | 12.2, 15.7% (about 100 samples each) | **28.8, 25.4%** | 19.9, 21.8% |
| Bursts of about 100 and 400 ms | 20.0, 20.0% | 17.2, 23.5% | 19.8, 19.5% | 19.2, 19.4% |

"Crowded" is two processors with six busy programs. Linux was WSL2, kernel 5.15, 100 ticks a second.

- **Linux kernel tick:** the kernel looks at these timers only at its tick. With 100 ticks a second, **the first known error (26–33% for a function after a sleep) remains with Go's method.** Short bursts also lost CPU: Go reported 9.1 s where the bursts took about 14 s, and at 1000 Hz only 0.9 s of 9.3 s. Kernels with a faster tick should do better [assumed].
- **Linux kernels 5.9 to 5.15** have a fault that can break these timers on new threads (golang/go#49065). Go's own test is skipped there on its builders.
- **macOS:** samples follow wall time, as on Windows, so a thread that is ready but waits for a processor is charged. On a Mac with more work than processors the total was 1.85 times the CPU used, while the shares stayed right. The report says that its total is time wanted, not time used.
- **Windows:** samples follow wall time, so a thread that waits for a processor or in a system call is charged. The period is fixed, so a program with the same rhythm can be misjudged.
- **Stacks deeper than 64 frames lose their outer end**, `main` included. The deep-stack test from #1001 pins the opposite and changes.

### The test, and how its bound was reckoned
Use 100 ms and 400 ms bursts of fixed work, 10 s of CPU, and assert that `first` holds **20% give or take 7 points**.
- Displacement: a signal comes at most one 10 ms tick late, and 10 ms of each 500 ms pair is 2 points.
- Chance: 1,000 samples have a standard error of 1.3 points; four of them are 5.
- Go stayed within 3.5 points in all eight long-burst runs. On crowded Windows that is observation, not reckoning.

**This test does not show the two known errors cured, because they concern short bursts, and today's sampler may pass it too.** The honest result is: gone on idle Windows, still there on a Linux kernel with 100 ticks a second, gone on macOS in the C probe, not shown gone on crowded Windows. `CLI_REFERENCE.md` ("Profiles") must say so.

A second test follows Go's `TestCPUProfileMultithreadMagnitude`: on Linux only, with threads that compute all the time, the total must be within 10% of the CPU the system reports. It is skipped on the faulty kernels.

## 3. Turning it on from `maxon profile run`

| Way | Judgement |
|---|---|
| **An environment variable** read before `main` | **Chosen.** Works on every system and any ordinary build. Every program already obeys such variables, for example `MAXON_MAX_PROCS` and `MAXON_PREEMPT`. |
| An inherited file handle | Needs a variable to name it anyway, and more code on each system. |
| The debugger writes a word into the stopped child | Keeps the machinery we want to delete, and the signed copy on macOS. |
| A special build | Contradicts "in every program". |

Form: `MAXON_CPU_PROFILE=<rate>:<path>`. The runtime creates the file only if none is there, for the user alone, and follows no link. It ignores the variable in a set-user-id program and removes it from its own environment, so children do not inherit it. Nothing listens, so nobody can start a profile in a running program from outside.

A program with no sidecar is refused as today. One built by an older release is refused with "rebuild it with this compiler".

## 4. Tasks and risks

Focused tests only. "All" = x64 Windows, x64 and arm64 Linux, arm64 macOS.

| # | Goal | Area | Depends on | Tested on | Size |
|---|---|---|---|---|---|
| 1 | The `.mxcpu` format, its reader, a report from a file. Invisible | `backend/abi.tsv`, new `mxdbg/mxcpu.maxon`, new `debugger/profile_cpu.maxon`, `profile_report.maxon` | #1001 | one host | medium |
| 2 | Buffer, walk, SIGPROF, timers, writer thread, start and stop on Linux and macOS. Invisible | new `runtime/cpuprofile.maxon`, `posix.maxon`, `green.maxon`, `sched.maxon`, `trace.maxon`, handler stubs in `backend/green*.maxon`, `abi.tsv` rows | 1, #993 | Linux, macOS, by `tests/runtime` programs | large |
| 3 | The profile loop on Windows. Invisible | `cpuprofile.maxon`, `monitor.maxon`, sleeps in `sched.maxon` and `eventqueue.maxon` | 2 | Windows | medium |
| 4 | One-thread programs, helper processes, exit and crash, the variable | `ir/linkswaps.maxon`, `output.maxon`, `environment.maxon`, start | 3 | all; final cost while off | medium |
| 5 | `CpuProfile` API and `maxon profile report` | new `stdlib/system/profile/`, `driver/`, docs | 4 | all | medium |
| 6 | **The substantial one:** `profile run` uses it, the external sampler goes | `debugger/profile_*`, `driver/profile.maxon`, `stdlib/system/sampler`, `runtime/profile.maxon`, specs, tests, docs, release notes, #539 | 5 | all: the whole profile group and the two tests above | large |

Tasks 2 to 6 are a chain because they share files. Only task 1 can run beside #993.

- **Tests for task 2:** a stop inside a stack growth, in a vDSO call and in a host call; thread end and record reuse; start and stop while other threads take samples; a full buffer; SIGPROF arriving inside the preemption handler.
- **What task 6 deletes and keeps** is in part 5. The sharing by thread CPU time goes, and so do the report's `ticks`, `waiting` and `[no capture]` parts, which describe the outside sampler.

**No probe task.** Go was measured on both systems. On native arm64 Linux it gave 18% to 20% where 20% is true. On macOS it gave 3% to 4% with short bursts and about 20% with long ones, which is why macOS has a method of its own.

**Risks**
1. **macOS signals reach threads in system calls.** The sampling thread skips a thread that sleeps in the runtime, but one in another system call is signalled at every tick. Task 2 must check that every such call is retried.
2. **One-thread programs** need thread-start code for the writer. This is the likeliest breach of the size limit.
3. **Growing stacks may change before landing.** Task 2 re-reads what landed. All handler code must be "stays" functions.
4. **Short Linux runs may give few samples** on slow-tick kernels, as in Go.

## 5. What task 6 deletes and keeps

**Deleted:** `profile_run`, `profile_launch`, `profile_memory` and `profile_lateness` in `maxon-bin/debugger/`; the public `stdlib/system/sampler`, `specs/debuggee-sampler.md` and the runtime rows that only the sampler uses, checked row by row; the functions of #539 if that issue is still open; `MAXON_PROFILE_EXIT_HOLD`, `MAXON_PROFILE_LOADER_HOLD` and the signed copy on macOS. Tests of what no longer exists go with it, each named in the commit.

**Kept for the debugger:** `walk.maxon`, the table of held threads, the debug port, the ptrace and Mach calls, and the pages. `Debuggee.maxon` and `Mach.maxon` use pieces of the sampler library, so those move to `stdlib/system/debuggee`. **Kept for the report:** `profile_report`, `profile_heap`. Tests that use `SampledProcess` only as an example of a type bound to a thread move to another such type. `tools/benchrun/harness/profile.maxon` passes `--rate=` and parses the text report, so it is checked. The Profiler row of `docs/INSPIRATIONS.md` changes with this task.

## 6. The programs that measured Go

Arguments: the rate, the seconds, 0 or 1 for jitter, the file. `go tool pprof -top` then gives the shares of `first` and `second`; 20% is true for `first` by construction.

Bursts of about 1 and 4 ms:

```go
package main

import (
	"fmt"
	"math/rand"
	"os"
	"runtime"
	"runtime/pprof"
	"strconv"
	"time"
)

var sink uint64
var wall [2]time.Duration

//go:noinline
func spin(n int) {
	x := sink
	for i := 0; i < n; i++ {
		x = x*6364136223846793005 + 1442695040888963407
	}
	sink = x
}

//go:noinline
func first(n int) { s := time.Now(); spin(n); wall[0] += time.Since(s) }

//go:noinline
func second(n int) { s := time.Now(); spin(4 * n); wall[1] += time.Since(s) }

// args: hz seconds jitter(0/1) file
func main() {
	hz, _ := strconv.Atoi(os.Args[1])
	secs, _ := strconv.Atoi(os.Args[2])
	jit := os.Args[3] == "1"
	n := 100000000
	best := time.Hour
	for i := 0; i < 5; i++ {
		s := time.Now()
		spin(n)
		if d := time.Since(s); d < best {
			best = d
		}
	}
	n = int(float64(n) * 1e6 / float64(best.Nanoseconds()))
	f, _ := os.Create(os.Args[4])
	if hz != 100 {
		runtime.SetCPUProfileRate(hz)
	}
	pprof.StartCPUProfile(f)
	end := time.Now().Add(time.Duration(secs) * time.Second)
	units := 0
	for k := 0; time.Now().Before(end); k++ {
		a, b := time.Duration(2+k%2)*time.Millisecond, time.Duration(2+(k/2)%2)*time.Millisecond
		if jit {
			a = 500*time.Microsecond + time.Duration(rand.Intn(4000))*time.Microsecond
			b = 500*time.Microsecond + time.Duration(rand.Intn(4000))*time.Microsecond
		}
		first(n)
		time.Sleep(a)
		second(n)
		time.Sleep(b)
		units++
	}
	pprof.StopCPUProfile()
	f.Close()
	fmt.Printf("hz=%d jit=%v units=%d work share=20.0%% wall share=%.1f%% wall cpu=%.2fs\n", hz, jit, units,
		100*float64(wall[0])/float64(wall[0]+wall[1]), (wall[0] + wall[1]).Seconds())
}
```

Bursts of about 100 and 400 ms: the same program with `100e6` in place of `1e6` in the line that sets `n`.
