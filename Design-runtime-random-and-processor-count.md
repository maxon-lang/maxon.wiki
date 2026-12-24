# Random numbers of the runtime without a system call at every draw, and the number of processors
STATUS: APPROVED in part (2026-12-24): point 7 and landing 2 are built now; the generator (points 1 to 6) is built with a seed for each table, #312 stage 5; point 9 is an issue of its own
REV:    1
BASE:   131413cb, tree clean, 2026-12-24 (read against Go 1.27.5)

The plan of [#999](https://github.com/maxon-lang/maxon/issues/999), parts 27 and 20 of [Design-Runtime-Audit](https://github.com/maxon-lang/maxon/wiki/Design-Runtime-Audit).

## The problem

A program that draws 1000 values of `HashSeed.random()` makes 1001 `getrandom` calls, one of them at its start; it should make 1. On Windows each draw loads the library and looks the function up again. A program whose mount list has a namespace's row above the control group's loses its CPU quota, and one on a kernel whose affinity mask passes 128 bytes runs on one processor.

Nanoseconds per operation, x64 Linux, 4 processors of a shared virtual machine, median of 5 (single runs vary by up to 30%):

| Operation | Maxon | Maxon, pinned seed | Go 1.27.5 |
|---|---|---|---|
| a draw (`HashSeed.random`, `maphash.MakeSeed`) | 270 | 24.9 | 5.2 |
| a draw, four at once | 89.5 | 54.8 | 1.4 |
| an empty map of integers | 37.1 | not measured | 35.3 |
| a map with one entry | 139 | 139 | 106 |

1000 maps of one entry make 1 `getrandom` call, the one at the start.

## Source facts

- `drawHashSeed` asks the system at every unpinned draw (`runtime/hash.maxon:73-80`), through `fillEntropy` (`:165-215`; `runtime/macos.maxon:884`, `runtime/wasi.maxon:193`). A refusal is a panic.
- **Making a table draws nothing:** a map takes the process's one seed at its first insert (`stdlib/collections/map/Map.maxon:572`). So this change makes no table faster; it gives #312 stage 5 (a seed per table) its cheap source.
- `Random` draws by `fillRandom`, another built-in than the hash seed's `drawHashSeed`; they share `fillEntropy` alone.
- The mount's root is tested before the file system's type (`runtime/cgroup.maxon:215`, the type from `:234`). Go 1.27.5 does the same. The affinity mask is 128 bytes (`runtime/linux.maxon:210`), Go's 8192.
- `Scheduler.processorCount()` computes the count again at each call (`runtime/sched.maxon:2921`), while the scheduler resolves its own once.

## Spec-surface facts

- No case pins the value of a pinned draw, or compares the interpreter's with the compiled program's. `specs/hasher.md:65` says so on purpose.
- `tests/runtime/a-program-that-hashes-nothing-runs-where-the-system-refuses-random-bytes.maxon` holds that such a program asks for nothing.
- `tests/support/runtime/denials.maxon` refuses a system call by seccomp, which is how a test shows that no further call is made.
- No case holds the order of the mount's checks, and none gives a mask wider than the program's.

## The approach

**1. Generator: Go's chacha8rand, byte for byte, as one portable scalar block.** A new `runtime/random.maxon` holds the record and Go's `block_generic`, `Init64`, `Next`, `Refill`, `Reseed`: 4 double rounds, 4 interlaced blocks, only the key words added back, reseed after 16 blocks. *Why:* exact output gives published test vectors, the only cheap proof that it is right; one scalar form serves all five targets, and a block is spread over 28 to 32 draws. *Refuses:* sharing `chacha.maxon` (row layout, 10 rounds, XOR into data, needs SSE4.1); a vector form now. A measured average over 10 ns a draw reopens this point. Today: 270 ns a draw, Go 5.2 ns.

**2. State: in the thread's context, seeded at its first draw.**
- The record (seed 4 words, buffer 32, next, limit, counter: 39 words) goes at the end of the context, which grows from 33 to 72 words. Go keeps it in `m` too. Limit 0 means "not seeded". The first draw then takes four words from the process's generator under its lock, reseeds that one, and runs the first block (Go's `mrandinit`, made lazy). So `sched.maxon` is not touched, a thread that never draws pays nothing, and the main thread needs no scheduler.
- The process's generator and its lock are words of `g.hashState`, laid out so that the secret and the generator's seed are adjacent. `hashAtStart` fills both with **one request of 40 bytes**, straight into place; its first block is made at the first use. That is the only seeding request: `drawHashSeed` reads `g.hashState`, so the link always keeps `hashAtStart` where it is reachable, and a program that hashes nothing, or uses only `Random`, still asks nothing at start. A pinned process asks nothing at all.
- A renewed thread keeps its state: the ended thread draws no more, so the stream continues and never repeats. Go reseeds only because its `m` is new.
- A thread with no context cannot draw, as it cannot allocate: `drawHashSeed` is called from program code alone. The comment says so; no fallback is written.
- Nobody is interrupted in a refill. The monitor stops program code only (`preemptibleAt`), and a draw neither parks nor yields; waiting for the lock puts the thread to sleep, not the green thread. So Go's `mp.locks++` is not copied, and the comment gives this reason. The context is read once per draw.
- *Refuses:* the thread block (absent without a scheduler); a block allocated on first draw; one system request per thread. A larger context is safe: C1 links its seed's own library, and `gate build --local` refuses a compiler built against another `runtime/`.

**3. `HashSeed.random()` unpinned draws from the generator. Amends #78 rulings 11.6 and 11.6a point 5** ("stays operating-system entropy, not a generator output"). *Why:* a hash seed must be unpredictable, not a key; ChaCha8 seeded with 256 bits of the system's gives that at about 1/50 of the cost. Also amends 11.6a point 4: unpinned, table seeds (#312) come from the thread's generator too; the two indexed streams are for a pinned process alone. A pinned draw stays as it is, `hashDrawn(index, secret)`, and so does the interpreter (its run's own numbers when unpinned). *Refuses:* a pinned draw taken from the generator, whose value would follow scheduling.

**4. A seed per table is not in this task, and needs no new one.** It is #312 stage 5 (open, accepted), where #79 was folded. It changes every pinned iteration order and what a clone keeps, and #312 orders it after stage 4. This landing gives it its cheap source.

**5. The wrong source is refused at compile time.** `builtins_library.tsv` gains the fact `callers=<library modules>`; `drawHashSeed` carries `callers=core`. The checker (`check/raw.maxon`, beside `rawDoorOf`) refuses a call from any other module, the library's included, as E3185 with its own words: it draws hash seeds; random bytes come from `Random.bytes`. #312 adds `collections/map` to the row. `fillRandom` needs no such fact: using it for a seed is slow, not unsafe. In the runtime, `randomFill` calls only `fillEntropy`, and `drawHashSeed` alone calls the generator, held by IR claims and by case 3 below. `HashSeed`'s documentation says that it is no key material. *Refuses:* renaming alone, and a lint over source text.

**6. A refusal at start stays a panic** (exit 2, today's text). *Why:* the table seed defends against chosen keys. A time seed can be guessed by whoever knows roughly when the process started, and the program would look healthy with the defence gone. Go degrades so as not to make binaries unusable; Maxon prefers a deterministic error. Supported kernels wait for entropy rather than refuse. After the start a draw cannot fail.

**7. Windows: `ProcessPrng` is found once.** Its address is kept in word 22 of the main thread's context (`contextProcessPrngOffset`, runtime scope), a word that on Windows only test threads use, as Linux uses it on the main thread for `contextPidfdProbeOffset`. `fillEntropy` reads it with acquire, looks it up when 0 and stores it with release, so `Random` and `hashAtStart` share it, and a program that draws nothing loads nothing. The library stays loaded for the life of the process; two threads that race both find the same address and leak no memory. Load with `LoadLibraryExA(name, 0, LOAD_LIBRARY_SEARCH_SYSTEM32)`, Go's `windowsLoadSystemLib`, here and in `libraryLoad` (`windows_socket.maxon`), so a library planted beside the program is never taken; the `LoadLibraryA` row goes. *Refuses:* a static import (this PE writer imports from kernel32 alone) and a new runtime global (an edit of every entry stub).

**8. Part 20's small mends, one landing.**
- *Mount list:* the test that the root starts with `/` moves below the file system type filter, just before the root is unescaped. Go 1.27.5 tests it first (`cgroup.go:303`); the comment states why Maxon differs: the kernel lists a bind-mounted namespace with the root `net:[...]`, and one such row above the cgroup's would lose the quota. A cgroup row whose root lacks the `/` stays malformed.
- *Mask:* `affinityMaskBytes` becomes **4096** (32,768 processors), in a `frameBuffer` in both `onlineProcessors` and `pinProcess`. Not Go's 8192: a frame area holds at most 4096 bytes, Linux can be built for at most 8192 processors (1 KiB of mask), and with no allocation the monitor could read it later.
- *`Scheduler.processorCount()` is a defect, mended here:* it computes the count again at each call, so a changed mask, quota or `MAXON_MAX_PROCS` makes it disagree with the scheduler. It becomes `procCount(schedulerOf(__Raw.threadContext()))`: the spec already says that asking installs the scheduler and that the count never changes. This is the only edit in `sched.maxon`.

**9. `procresize`: not built now.** It changes a rule programs rely on (the count is resolved once, before `main`).
- *Stages:* (a) the processor array, steal order and service snapshot sized for the affinity, the active count its own word, the limits re-read without allocating: no behaviour changes; (b) a stop of the world that resumes (Go's `stopTheWorldWithSema`, `startTheWorldWithSema`; today's stops only end the process); (c) `procresize` and `(*p).destroy`: run queues to the global queue, `timers.take`, free lists and stacks flushed, the deadlock and idle arithmetic, every walk of `madeProcs`; (d) `sysmonUpdateGOMAXPROCS` once a second, skipped under `MAXON_MAX_PROCS`, with documentation.
- *Size (estimate):* 600 to 1000 lines over about ten runtime files, (b) and (c) the risky part.
- *Worth:* only a long-running program whose quota changes while it runs (`docker update`, a Kubernetes in-place resize, a systemd property). After a cut, too many processors spend the quota early in each period and the group is throttled for the rest of it (100 ms by default): tail latency. After a raise, the program does not use the new share. A restart mends both, and a quota set before the start is read correctly today.
- *Recommendation:* close #999 with landing 2 and move this to its own issue, built when a user needs it.

## Landing 1: random numbers

| # | File | Case and assertion | Red today because |
|---|---|---|---|
| 1 | `tests/runtime/a-generator-gives-the-published-words-of-its-seed.maxon` | seed `ABCDEFGHIJKLMNOPQRSTUVWXYZ123456`: word 0 `b773b6063d4616a5`, 31 `0f8f9ff0a65a3d43`, 32 `ccf065f7190ff080`, 123 `861d6c139c06c871`, 124 `5f41df72e05e0487` (first after the reseed), 371 `ddd9c6d34bffa11f` | no generator |
| 2 | `tests/runtime/a-thousand-hash-seeds-are-drawn-with-the-system-refusing-more-random-bytes.maxon` (Linux; `denials.callRefused`) | getrandom refused before the first draw; 1000 draws succeed and all differ | the first draw panics |
| 3 | same file | then `randomFill` answers refused: keys never come from the generator | not reached |
| 4 | `tests/runtime/two-threads-draw-two-streams.maxon` (`startTestThread`) | 1000 draws on each of two threads share no value, and the two generators' seeds differ | no generators |
| 5 | `tests/runtime/the-system-s-random-function-is-found-once-on-windows.maxon` | after one fill, a kept address replaced by kernel32's `IsBadReadPtr` (0 for good memory) makes the next fill answer refused | each fill looks it up again |
| 6 | `maxon-bin/check/` test | `drawHashSeed` called from a library module other than `core` is E3185; from `core` accepted | accepted |
| 7 | `specs/hasher.md`, `maxon-bin/interp/hash.maxtest` | four literal seeds of one pin, the same in both | **green today, on purpose**: record the values at the base commit; nothing holds them now |

Kept unchanged: both `...refuses-random-bytes` cases, the linked-symbol case (keep the names `drawEntropy` and `fillEntropy`), the hasher.md draw cases. "Two runs draw different numbers" is held by `execute-of-a-program-built-without-hash-env-...`.

**Files:** `runtime/random.maxon` (new), `hash.maxon`, `windows_socket.maxon`, `README.md`; `maxon-bin/backend/abi.tsv`; `ast/builtins_library.tsv` and the header of `builtins_functions.tsv`; `ir/runtime_entries.tsv` (texts); `check/raw.maxon`, `diag/messages.tsv` and `codes.tsv`; `tools/gen/builtin`; `stdlib/core/Hasher.maxon` (comment); the tests above.
**Documentation:** STDLIB_REFERENCE (`HashSeed.random`: from a generator seeded once from the system; a refusal ends the program at its start), COMPILER.md, the README rows (same algorithm as Go's chacha8rand and `rand.go`; "as it finds ProcessPrng"). `Random`'s texts stay true. Comments name the Go function each piece copies, as `maxon-bin/AGENTS.md` requires, and carry no notice or source of the vectors.
**Obligations:** `gate generate` and `gate site`; no release note (nothing breaks); no new seed. The commit message gives the time of a draw and of a one-entry map before and after for each host measured, names hosts not measured, and the count of getrandom calls (1).

## Landing 2: processor count (after 1)

| File | Case and assertion | Red today because |
|---|---|---|
| `tests/runtime/a-cgroups-cpu-quota-is-read-as-go-reads-it.maxon` | `50 22 0:4 net:[4026532008] /run/netns/x rw - nsfs nsfs rw` above the cgroup2 row still gives `/sys/fs/cgroup/a/b` | malformed |
| same file | a cgroup2 row whose root lacks `/` is malformed | green guard |
| `tests/runtime/a-kernel-built-for-8192-processors-tells-how-many-it-gives.maxon` (Linux) | a seccomp filter (new `callRefusedBelow` in `denials.maxon`, on the call's second argument) fails `sched_getaffinity` with EINVAL for sizes under 1024; `availableProcessors()` is as before the filter | gives 1 (needs a host of 2 or more) |
| `specs/scheduler-processor-count.md` | `processorCount()` is the same after `Process.setEnvironmentVariable("MAXON_MAX_PROCS", ...)` names another count | follows the variable |

**Files:** `runtime/cgroup.maxon`, `linux.maxon`, `affinity.maxon`, `sched.maxon` (`osProcessorCount` only), those tests, `docs/DIFFERENCES.md` (the mount test and mask size), and line 13 of that spec ("the machine's logical processor count" is stale). No generated layout, release note or seed.


## Staging

Two landings, as the issue's two parts are two deliverables: random numbers, then the processor count. `procresize` is in neither.

## Open questions

1. Approve landings 1 and 2 as planned.
2. `HashSeed.random()`, unpinned, comes from a generator that the system seeds once, in place of the system's entropy at each draw (amends #78, rulings 11.6 and 11.6a).
3. `procresize`: not built now, and moved to an issue of its own.

## Amendments

None.

---
