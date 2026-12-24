# Files, the environment and directories behave as Go's `os` package has them

**STATUS: APPROVED 2026-12-24; all points landed in 18d6c995, the review's findings follow in the last landing**

REV: 1. BASE: 375d7d9c42, tree clean, 2026-12-24. Issue: maxon-lang/maxon#990 (part 24 of [the runtime audit](Design-Runtime-Audit)).

Each point was shown by a program beside the same program in Go 1.27.4 before it was planned, except where its section says otherwise.

**Not built: `GetTempPath2W` (section E, second half).** Its difference shows only for a process running as SYSTEM, so no program on a development machine or in the gate can show it.

## A. Writing over a file: one door, OPEN_ALWAYS then truncate (Go's `syscall.Open`)

**Decided.** There is one door for "open for writing, replacing": a function in `runtime/os.maxon` (call it `createFile`,
the only `CreateFileW` of a disk path that writes) taking the wide path, access, security attributes, a disposition, flags and
`win32Address`. The disposition `replacing` (a Maxon value, not a Win32 one) opens with `OPEN_ALWAYS` and truncates. The
constant `createAlways` is deleted, so CREATE_ALWAYS cannot come back at any site. `openWide` becomes
`enterBlocking`, `createFile`, `exitBlocking`, free the path. `openFileBytes` (write, writeExecutable), `writeFile`,
`openStreamFile` and `openSidecar` all ask `replacing` through it (`openSidecar` runs at the exit door with no blocking
bracket and an already wide path, so it calls `createFile` directly; `openStreamFile` passes its inheritable security).

**How "it existed" comes back with no second reading.** It does not leave the door. `createFile` reads `GetLastError` once,
on the line after `CreateFileW`, into a local, inside whatever bracket its caller holds. On `invalidHandle` that value is the
failure and is stored at `win32Address`. On a handle it is either 0 (made) or `ERROR_ALREADY_EXISTS` (183, existed), as
CreateFileW's documentation states for OPEN_ALWAYS; for 183 the door truncates by
`SetFileInformationByHandle(FileEndOfFileInfo = 6, 8-byte zero)` (Go's `Ftruncate`, `syscall_windows.go` 669-677, not
`SetEndOfFile`). No caller ever reads the last error of a successful open. `openStreamFile` stops using `unopenedCode` for its
open: it passes a local `win32` and hands that code to `keptStreamHandle`'s caller, because after a failed truncate the
thread's last error is CloseHandle's, not the truncate's.

**A truncate that fails.** As Go (`syscall_windows.go` 467-483): `ERROR_INVALID_PARAMETER` on a handle whose `GetFileType`
is `FILE_TYPE_PIPE` or `FILE_TYPE_CHAR` is success (a `\\.\pipe\` name, `NUL`, `CON`). Any other failure closes the handle,
stores the truncate's error at `win32Address` and gives `invalidHandle`; the caller's table maps it (`writeFailures`,
`openFailures`), as it maps an open's error.

**Race named.** Open and truncate are two steps where CREATE_ALWAYS was one. A reader that opens the file between them reads
the old content whole, which is a state the file really had; no reader can see a state CREATE_ALWAYS would have hidden
except that one, and Go accepts the same window (go.dev/issue/38225).

Effect (probe 1): `File.writeText`, `File.writeBinary`, `FileWriter.open`, a child's output to a file, a coverage or heap
sidecar, over a hidden or system file, succeed and keep the file's attributes (Go adds Archive; so does the system here).
A read-only file still refuses (OPEN_ALWAYS with GENERIC_WRITE is ACCESS_DENIED), and the running executable still refuses
as busy (`specs/file-io.md` write-text-over-the-running-executable-throws-busy stays green).

Refused: a per-site OPEN_ALWAYS at four sites; reading the last error a second time after the open; `SetEndOfFile` (Go does
not use it); restoring CREATE_ALWAYS for any caller; handing "existed" out of the door as a flag.

Rows: `maxon-bin/backend/abi.tsv` gains `import windows SetFileInformationByHandle - -` (regenerate `ast/imports_gen.maxon`).
Interpreter: no arm (it models no attributes; the comment at `interp/handles.maxon` `writtenExisting` that names CREATE_ALWAYS
is corrected to say "an open that replaces empties it"). POSIX: unchanged (O_TRUNC is atomic).

Acceptance (all `specs/file-io.md`, x64-windows only unless said):
- `write-text-over-a-hidden-file-replaces-it` — `attrib +H` (Subprocess, as `a-read-only-file-and-directory-are-deleted-...`
  does `+R`), then `File.writeText`, `File.writeBinary`, `FileWriter.open` each succeed and the content is the new text; red
  today: accessDenied.
- `a-child-s-output-goes-into-a-hidden-file` — `OutputDestination.file` at a `+H` file; red today: spawn failed, os error 5.
- `write-text-of-shorter-content-leaves-nothing-of-the-longer` — every target; green today, pins the truncate.
- `write-text-to-the-null-device-succeeds` — `File.writeText(FilePath from "NUL")`; green today, pins the CHAR exception.

## B. Exclusive create does not follow a final link (Go: CREATE_NEW plus FILE_FLAG_OPEN_REPARSE_POINT)

**Decided.** In `openFileBytes`, a `createNew` open adds `fileFlagOpenReparsePoint` to its flags
(`syscall_windows.go` 436-438). It is the only CREATE_NEW site (`os.maxon` 1238), so every exclusive door gets it:
`File.createText`, `FileWriter.openNew`, the private open of `File.replace`, `writeNewFile` of `replaceWhole`/`copyWhole`.
A name held by any link, dangling or not, is `alreadyExists` (ERROR_FILE_EXISTS 80, `failureOf` 467-475). POSIX already
answers so (O_CREAT|O_EXCL never follows a final link).

Refused: checking `File.linkMode` before the create (a race and a second call); a dedicated error case for "a link is there".

Acceptance (`specs/file-io.md`):
- `create-text-at-a-dangling-link-throws-already-exists` — x64-windows: a dangling junction (`mklink /J`, no privilege; the
  implementer checks it is red today; if CREATE_NEW through a dangling junction is refused today already, the case uses a file
  symlink, which this machine and CI's elevated runners make); asserts `FileWriteError.alreadyExists` and that the link's
  target was not made. Red today (probe 2): ok, target created.
- the same case for the POSIX targets with `ln -s`; green today, pins the agreement.

## C. One Windows stat, copying `stat_windows.go`

**Decided.** One function in `runtime/os.maxon`, `statRecord(path, followSurrogates, errorAddress, sets record)`, is the
only place Windows answers what is at a path. It copies Go's `stat` line for line:
1. `GetFileAttributesExW`; FILE_NOT_FOUND / PATH_NOT_FOUND / BAD_NETPATH end at once (notFound).
2. Success with no REPARSE_POINT attribute: that data is the answer (file type unknown, so regular or directory).
3. `ERROR_SHARING_VIOLATION`: `FindFirstFileW` of the path; its record is the answer where it has no REPARSE_POINT
   attribute (pagefile.sys, hiberfil.sys, swapfile.sys); a FindFirstFileW failure is the answer.
4. Otherwise `CreateFileW(no access, fileShareAll, OPEN_EXISTING, BACKUP_SEMANTICS | OPEN_REPARSE_POINT)`, retried with
   GENERIC_READ on `ERROR_INVALID_PARAMETER` (consoles); its failure is the answer. Then `statHandle`: `GetFileType`
   (PIPE and CHAR answer at once), `GetFileInformationByHandle`, and for a reparse point the tag from
   `GetFileInformationByHandleEx(FileAttributeTagInfo = 9)` (Go's `newFileStatFromGetFileInformationByHandle`).
5. Where `followSurrogates` and the tag is a name surrogate (`tag and 0x20000000`, symlink and mount point), reopen with
   BACKUP_SEMANTICS alone and `statHandle` that. A non-surrogate (app execution alias, cloud file, dedup, a third-party tag) is
   never followed: it is reported as itself.
`File.linkMode` asks `followSurrogates = false`, except that a path ending in a separator follows (Go's `lstatNolog`).
Difference kept, with its reason: the handle is opened with `fileShareAll`, where Go asks share 0, so that no other open is
refused while the stat holds it (the delete-while-open contract the audit already justifies).

The record holds attributes, tag, file type, size and the three times; `osFileStat` (`File.info`), `osFileMode` (both
`File.mode` and `File.linkMode`) and D's predicates read it. `objectInformation`, `linkTargetInformation`, `linkModeOf` and
`directoryRecord`'s use for a tag go away (its FindFirstFileW stays for step 3 and the listing). `recordKind` becomes the one
kind function of a record, Go's `mode()` in a single kind:
- a name surrogate: `symbolicLink` for IO_REPARSE_TAG_SYMLINK, `irregular` for a mount point (Go: ModeIrregular, no ModeDir);
- otherwise CHAR `characterDevice`, PIPE `namedPipe`;
- otherwise the directory attribute `directory` (a cloud-file directory: Go sets ModeDir|ModeIrregular and `IsDir()` is true;
  Maxon's mode is one kind, and the one a walker acts on is `directory`, so `Directory.lookAt` and `createAll` keep treating a
  OneDrive folder as a directory);
- otherwise for a reparse point AF_UNIX `socket`, DEDUP `regular`, any other tag `irregular`;
- otherwise `regular`.

**Answers this gives.** An app execution alias (`%LOCALAPPDATA%\Microsoft\WindowsApps\bash.exe`): `File.info` succeeds with
the alias's own size (0) and times, `isDirectory` false, `isReadOnly` from its attribute; `File.mode` and `File.linkMode`
kind `irregular`, no permission bits (`modeNoPermissionsFlag`, as every Windows mode). pagefile.sys: `File.info` the size and
times of its directory record (probe 4: 18552713216 bytes), `isReadOnly` false, `File.mode` and `File.linkMode` `regular`.
`Directory.list` of an alias or of pagefile.sys stays `listFailed` (Go's `ReadDir` fails too: 1920 and a sharing violation);
a listing of a directory that holds an alias names it, unchanged. Junctions and symlinks answer as today (probe 3).

Refused: following every reparse tag (today's `openLinkTarget` in `info`/`mode`); reading the tag from the parent's record
(stale, and absent for a drive root); a second kind word for "irregular directory"; a stat per door.

Rows: `abi.tsv` gains `import windows GetFileInformationByHandleEx - -`. Interpreter: no arm (no links or attributes modelled).

Acceptance (`tests/runtime/`, x64-windows only, since a fixture needs `__Raw`):
- `a-reparse-point-that-names-nothing-is-reported-as-itself` — makes a file with 5 bytes and a directory, sets a
  third-party (non-Microsoft, GUID) reparse tag on each with `DeviceIoControl(FSCTL_SET_REPARSE_POINT)`; asserts the file's
  `File.info` size 5 and not a directory, `File.mode` and `File.linkMode` `irregular`, `File.exists` true; the directory's
  `File.mode` `directory` and `Directory.exists` true. Red today: info and mode throw `failed` (probe 3's alias). The implementer
  confirms an unprivileged process may set such a tag; if it may not, the case uses the first alias found under
  `WindowsApps`.
- `the-page-file-is-read-from-its-directory-record` — finds `pagefile.sys`, `swapfile.sys` or `hiberfil.sys` by listing the
  roots of drives C and D, then asserts `File.info` size > 0, `File.mode` and `File.linkMode` `regular`, `File.exists` true.
  Red today: busy, and exists false (probe 4). Where none is found it says so on stdout and passes, as Go's `TestStatPagefile`
  skips; no new host word.

## D. `File.exists`, `Directory.exists`, `Directory.isDirectory` answer as `os.Stat` on every target

**Decided.** They are `os.Stat` succeeding (and, for the two directory predicates, reporting a directory), links followed,
on every target. The POSIX arms already are (`posix.maxon` 376-385: `pathEntryAt(followLinks: true)`): only Windows changes,
folding `osExists` and `osIsDirectory` onto C's `statRecord(followSurrogates: true)` with any failure false. Windows
`osEntryExists` (the delete's question "is any entry there, a dangling link included", `os.maxon` 523) becomes
`statRecord(followSurrogates: false)`, matching POSIX's `followLinks: false` (`posix.maxon` 389-392). The PATH lookup
`programIn` (`subprocess.maxon` 2817) and `directoryAt` (`subprocess.maxon` 2515) are the same question and route through it
too, as Go's `exec.LookPath` uses `os.Stat`. `removeEntry` and `imageMapped` keep their own `GetFileAttributesW` of the link
itself: a delete asks about the entry, not its target.

Answers: a dangling symlink or junction does not exist and is no directory; a junction to a directory is one; pagefile.sys
exists; an app execution alias exists and is no directory.

`File.exists` is true for a directory on every target, and was meant to be: its own doc comment says "a file or a directory"
(`File.maxon` 225) and `Directory.entryAt`'s comment relies on it following links (`Directory.maxon` 186). The defect is
`docs/STDLIB_REFERENCE.md` 1785 ("True when a file exists at `path`"), which is corrected.

Refused: a Windows-only meaning; keeping `GetFileAttributesW` for exists (it answers for the link); making `File.exists`
false for a directory (a breaking change with no reason; Go has no such predicate and `os.Stat` succeeds for a directory).

Acceptance (`specs/directory.md` or `specs/file-info.md`):
- `exists-follows-a-link-and-a-dangling-one-is-not-there` — x64-windows with junctions (`mklink /J`), the POSIX targets with
  `ln -s`: a link to a directory: `Directory.exists` and `File.exists` true; the target removed: both false,
  `Directory.isDirectory` false, `File.linkMode` still answers (irregular on Windows, symbolicLink on POSIX). Red today on
  Windows (probe 3: true, true, true); green on POSIX.
- C's page-file case asserts `File.exists` true.

## E. The empty command line: built. The SYSTEM temporary directory: built.

**Empty command line: refuted, built.** A program can show it without elevation: a launcher that creates the process with
`NtCreateUserProcess` (or `RtlCreateProcessParametersEx`) and an empty `CommandLine` hands the child an empty
`GetCommandLineW`; CreateProcessW fills one in (probe 5), the native API does not, and Go's `exec_windows.go` 94-102 exists
for it. Decided: `processCommandLine` (`os.maxon` 775), the one reader of `GetCommandLineW` that both splitters
(`osArgs`, Windows `appendCommandLineArg`) use, gives, for a line of zero units, the executable's path in quotes
(`executableText`), so both splitters see one argument; where the path cannot be read, `""`, one empty argument, as Go's
`Executable()` error gives `[]string{""}`. A line of blanks splits to no argument, as Go's `commandLineToArgv`.
Acceptance: `tests/runtime/an-empty-command-line-gives-the-program-s-path-alone.maxon`, x64-windows: the program writes 0 at
the first unit of the buffer `GetCommandLineW` returns (the process's own, writable; this is the hold-point that the
launcher's empty line reaches), reads `CommandLine.args()` and `__Builtins.commandLineArg(0)`, restores the unit; asserts
one argument equal to `Process.executablePath()`. Red today: zero arguments.

**GetTempPath2W: built.** The difference shows only for a process running as SYSTEM, which needs elevation; but a program
that runs as SYSTEM (a service) is a program that shows it, and it is the reason the function exists: SYSTEM's `GetTempPathW`
is the world-writable `C:\Windows\Temp`, `GetTempPath2W` the ACL'd `C:\Windows\SystemTemp`. No unprivileged route exists.
Decided as the audit says: `osTemporaryPath` finds `GetTempPath2W` once with `libraryFunction(libraryLoaded("kernel32.dll"))`
(as `eventqueue.maxon` 1250 finds `timeBeginPeriod`), cached, and calls it by `__Raw.callHost2`; where it is absent,
`GetTempPathW`. Go's `useGetTempPath2` (`file_windows.go` 284-293). The trailing-separator rule is unchanged. Acceptance:
`tests/library/the-system-s-temporary-directory-is-what-its-variables-name.maxon` keeps passing (its comment and the doc
comment of `Directory.temporary` name GetTempPath2W); a `tests/runtime` case asserts, only where the process's token is
SYSTEM (`Process.maxon` already reads the token), that the path is `%SystemRoot%\SystemTemp`, and elsewhere says so and
passes. Not red on any machine a gate runs: this is said in the commit. Interpreter: unchanged (`interp/files.maxon` 877
models a user's variables; it runs as no SYSTEM).

## F. `Directory.currentPath()` throws `PathResolveError`

**Decided.** `public static function currentPath() returns FilePath throws PathResolveError`, on every target and in the
interpreter, as Go's `Getwd` returns an error (`os/getwd.go` 26). The error is the existing `PathResolveError`
(`FilePath.maxon` 34: notFound, accessDenied, failed), mapped by the existing resolve table (`os.maxon` 498: notFound,
accessDenied, else resolveFailed): naming the working directory is resolving a directory's path, and the three cases are the
three answers getcwd has (ENOENT for a removed directory and for Linux's "(unreachable)", which `linux.maxon` 370-382 already
maps to ENOENT; EACCES from macOS's getcwd; anything else). No new error type. The runtime entry `osCurrentPath` gains an
`errorAddress` (`maxon-bin/ir/runtime_entries.tsv` 434 and 1051) and the builtin `directoryCurrentPath` an error column
(`maxon-bin/ast/builtins_library.tsv` 637). Windows: `GetCurrentDirectoryW` with a buffer grown to the length it asks (Go's
`syscall.Getwd`, `syscall_windows.go` 596), its error through the table; no Windows program can show a failure (probe 7:
Windows refuses to delete or rename a working directory, and a deny ACL does not fail it), so the Windows arm is the same
signature and no Windows case. Go's `$PWD` shortcut is not copied: Maxon's answer is the kernel's, and the shortcut gives a
spelled path that may hold a link, which `currentPath` has never given. Interpreter (`interp/os.maxon` 143):
`entryOsCurrentPath` answers notFound where its modelled working directory is not a directory of its file system, else its
text (the implementer reads whether the model lets a program remove it; if it cannot, the arm only stores success).

Callers:
- `stdlib/system/pidspace/PidSpace.maxon` 279-283 `sweepBeside`: `try target.parent() otherwise (try Directory.currentPath()
  otherwise return)`: a sweep is best effort and already skips what it cannot remove.
- The tree's own programs compiled by the tree's compiler (`tools/convert`, `tools/probes`, `tools/benchrun`): use the door
  directly; those already throwing `Failure` rethrow it as their `Failure`; `tools/convert/layout.maxon` 148 likewise.
- The seed wall: `maxon-bin/`, `tools/gate/` (and its generated copy `tools/gate/replay/line_gen.maxon`,
  `tools/fuzzshards/replay/line_gen.maxon`) are compiled by the seed against its own library, where `currentPath` throws
  nothing. One helper per tree holds the only `#if bootstrap(true)` branch: in `maxon-bin`, an `export function
  workingDirectory() returns filepath.FilePath` in the lowest module the callers share (`project`, which owns
  `absolutePath`, the widest caller); in `tools/gate`, in `sys` beside `absolutePath`, throwing `sys.Failure`; and
  `maxon-bin/replay/line.maxon`, which `tools/` copies and which can import neither, carries its own branch. Under `#else`
  the maxon-bin helper ends the compiler with `maxon: the working directory cannot be read (<case>): change to a directory
  that exists` on standard error and exit 1: the working directory gone is the environment's fault, named with its fix, not a
  crash. Every one of the ~25 callers in `maxon-bin/` routes through the helper (none keeps its own `try`); the renewal of the
  pin deletes the branch. Callers that return `Option` keep returning through the helper too: one behaviour.
- Specs (83 lines in 10 files), tests (12 lines in 6 files, including the literal that
  `tests/servers/harness/no-case-reads-the-working-directory-for-the-checkout.maxtest` pins), docs: each call becomes `try
  Directory.currentPath() otherwise panic("no working directory")` or the case's own handling.

Refused: a panic or a fatal door; an `Option`; a new error type; Go's `$PWD`; per-site `#if bootstrap` branches.

Acceptance: `specs/directory.md` `current-path-of-a-removed-directory-throws-not-found`, `unsupported-targets: x64-windows`
(and wasm32-wasi): the program runs itself as a child whose working directory is a fresh temporary directory; the child
deletes that directory and asserts `currentPath` throws `PathResolveError.notFound`. Red today: panic, exit 2 (probe 7).
Release note owed (breaking): see the list below.

## G. The POSIX environment: one store under the runtime lock, entries owned, a snapshot for every reader

**Decided.** The environment of Linux, macOS and wasm32-wasi is one store in `runtime/environment.maxon`, apart from the
process's start vector: a vector of pointers to `NAME=value\0` texts, its count and capacity, and a runtime lock word.
- **Lock:** the runtime's `lock`/`unlock` (`sched.maxon` 1879-1893, Go's `lock_spinbit.go` `lock2`). It works before the
  scheduler exists (uncontended, one thread; `lock2`'s comment: a wait there is a fatal error, and none can happen) and on
  wasm32-wasi (one thread). Its rule binds the store: the holder never enters a blocking call (`enterBlocking`'s check), so
  every hold is a copy, a search or a swap, and allocation of a grown vector is the only allocation under it (order: the
  environment lock, then the heap's; never the reverse). Go uses an `RWMutex`; a plain lock is enough because no reader holds
  it for longer than a copy, and the runtime has no read-write lock that works before the scheduler.
- **Ownership:** until the first change the store is the start vector's entries, read under the lock. The first change copies
  every entry into a text block of its own; from then on the store owns every text. A set allocates the new text before
  taking the lock, replaces the slot of the name (or appends), and frees the replaced text under the lock; an unset removes
  the slot keeping the order of the rest (Go blanks the slot and `Environ` filters; removing it gives the same order with no
  filter) and frees its text. Setting a name to its current value still replaces it (Go does too). Nothing else holds a
  pointer into the store, so the free is safe: there is no grace period to wait for.
- **Readers copy out under the lock:** `environmentValueOf` (today an interior pointer) becomes a copy into the caller's
  room or a new block, for `osEnvironmentVariable`, `environmentIsSet`, `osEnvironmentBytes` (hash, heapprofile, input,
  output, sanitize, debugstream), `searchPathText` (`subprocess.maxon` 3199), Process.maxon 509, affinity, sched, schedtrace.
- **A child's vector:** `environmentSnapshot()` makes, under the lock, one block holding the pointer vector and the texts
  after it, which the spawn owns and frees after the call that reads it returns: `subprocess.maxon` 3334 (clone/execve and
  posix_spawn), `linux_reaper.maxon` 397 (freed once the reaper has exec'd or reported), `macos_anchor.maxon`,
  `startroles.maxon` 61. The child side of a fork/clone never touches the lock: it reads only its parent's snapshot.
- **The start vector stays the system's:** argv and the tail (Linux auxv, macOS apple strings) are read from the original
  start, which never changes; `publishEnvironment`, `storedEntry` and the republishing of `processStartAddress` are deleted.
  wasm32-wasi's `wasiProcessStart` still makes the start once from the host's lists.
- **No map.** Lookup stays a walk of the vector, as libc's `getenv` and today's code walk it. The memory bound comes from
  freeing replaced texts, not from the map; no program shows the walk's cost (a set walks ~20-200 entries).
Go: `syscall/env_unix.go` (envLock, envs, Setenv replace-in-place, Unsetenv, Environ copies under RLock). Windows is unchanged:
the system's block is the only store (`env_windows.go`). macOS libSystem's own `environ` does not see Maxon's changes; no
program has shown a libSystem call reading a changed variable, so it is not built, and the docs say what they say today.

Refused: a QSBR grace period (its readers are scheduler processors only, and a reader here can be pre-main or a reaper);
hazard pointers; leaking old blocks; a map; republishing the start vector; a lock-free read of the vector.

Acceptance: `tests/run/a-million-sets-of-one-variable-keep-the-memory-flat.maxon` (named for the audit's case; 200,000 sets
so it stays under 2 s): reads its own resident memory through the API `tests/library/process-open-rows-read-this-process-and-its-child.maxon`
uses, before and after, and asserts growth under 16 MB; `unsupported-targets: wasm32-wasi`. Red today on Linux (probe 8:
~800 MB for 200,000) and macOS; green on Windows.

## H. One snapshot door for the environment

**Decided.** `__Builtins.osEnvironmentEntry(index)` is removed. `__Builtins.osEnvironmentEntries()` gives the whole
environment in one call, the same array shape `osArgs` gives (`pushBytes`), and throws `ProcessIntrospectionError.
environmentUnreadable` through an error address where the system hands over none (Windows `GetEnvironmentStringsW` NULL,
wasi's lists unreadable): the lone-NUL marker, a sentinel, goes with the index door. Windows: one `GetEnvironmentStringsW`,
walked once, freed (`env_windows.go` `Environ`); POSIX: a copy of G's store under its lock (`env_unix.go` `Environ`).
`Process.currentEnvironmentEntries` keeps its signature and becomes the door's result; `environmentUnreadableByte`,
`EnvironmentUnreadableByte` and the three-answer prose go. Its callers (`Subprocess.maxon` 1253, `driver/compile.maxon` 826,
`tools/probes/child.maxon` 145) are unchanged, so no seed wall. Rows: `builtins_library.tsv` (the row renamed, error column),
`runtime_entries.tsv`. Interpreter: `entryOsEnvironmentEntry` (`interp/os.maxon` 662) becomes `entryOsEnvironmentEntries`
over `MachineEnvironment` (a copy of its list); `interp/environment.maxtest` 54 follows.

`tests/library/an-environment-entry-past-the-last-is-empty.maxon`: its subject, the index door's answer past the last entry
and its lone NUL, no longer exists: it is deleted, and the commit names it and says so. What it pinned that still exists moves
to `tests/library/the-environment-is-read-whole-in-one-call.maxon`: some entries, each holds `=`, and the value after the
first `=` of each is `Process.environmentVariable` of its name.

Acceptance: `tests/run/a-concurrent-unset-never-shortens-a-snapshot.maxon` (probe 9's program: a service unsets and sets 1000
churning names while main takes snapshots and counts 200 untouched names; asserts every snapshot holds all 200 and none holds
more), every target with a scheduler (`unsupported-targets: wasm32-wasi`). Red today on Windows and Linux (probe 9).

## I. Linux `directoryResolve` walks the path, as Go's `walkSymlinks`

**Decided.** The Linux arm stops reading `/proc/self/fd`. It copies `path/filepath/symlink.go` `walkSymlinks`: a relative
input is first joined to the kernel's working directory (`currentDirectoryRead`, the getcwd syscall, which needs no `/proc`),
since `resolvedPhysically` answers an absolute path (Go's callers write `Abs` then `EvalSymlinks`, as probe 10 does: that
pair is the like for like); then component by component, `.` dropped, `..` popping the resolved prefix, each component
`newfstatat(AT_SYMLINK_NOFOLLOW)`, a link read with `readlinkat` and its text spliced in (an absolute target restarting from
`/`), a non-directory before the last component ENOTDIR, at most 255 links (Go's bound) and then `failed`. Errors go through
the existing resolve table (`os.maxon` 498). Needs search permission on the parents only, as `O_PATH` did (probe 10). A
removed working directory now gives notFound from getcwd, where `/proc` gave the old path with " (deleted)" appended. macOS
(`F_GETPATH`) and Windows (`GetFinalPathNameByHandleW`) are unchanged: neither needs a mounted file system. Go's
`EvalSymlinks` on Windows does not follow junctions since 1.23; Maxon's does and a spec pins it: not this task.

Refused: keeping `/proc` (shown failing with it covered, probe 10); `fchdir`+`getcwd` (changes the process's directory under
every thread).

Acceptance: `specs/filepath-resolved-physically.md`:
- `resolved-physically-of-a-removed-working-directory-is-not-found` — Linux and macOS (`unsupported-targets: x64-windows,
  wasm32-wasi`), the child of F's case shape deletes its working directory and resolves `.`; asserts notFound. Red today on
  Linux: a path ending " (deleted)".
- `resolved-physically-refuses-a-loop-of-links` — POSIX; `a -> b`, `b -> a`; asserts `failed`. Pins the bound.
- the existing cases (links, `..`, notFound, fixed point, relative input) stay green. The `/proc`-covered run is shown by
  probe 10 and named in the commit; no CI host may unmount `/proc`, and no host word is added for it.

## Pieces, areas, models

One landing: C, D share the one stat function. The implementers run the
pieces in parallel in one tree; `runtime/os.maxon`, the two `.tsv` tables, `docs/STDLIB_REFERENCE.md` and `RELEASE_NOTES.md`
are shared, each piece owning only the functions and rows named.

| Piece | Area (exclusive unless named shared) | Model |
|---|---|---|
| P1 Windows files: A, B, C, D | `os.maxon`: the constants, `openFile`, `openFileBytes`, `openWide`, `writeFile`, `createFile`, `osFileStat` through `recordKind`, `osExists`/`osIsDirectory`/`osEntryExists`/`directoryAt`; `coverage.maxon` Windows `openSidecar`; `subprocess.maxon` `openStreamFile`, its caller's code handling, `directoryLimitRefused`, `programIn`; `abi.tsv` two import rows + `ast/imports_gen.maxon`; `interp/handles.maxon` the comment; `specs/file-io.md`; the D spec; C's two `tests/runtime` cases | Opus |
| P2 E: command line and temp path | `os.maxon` `processCommandLine`, `osTemporaryPath`; `stdlib/system/directory/Directory.maxon` the doc comment of `temporary`; `tests/library/the-system-s-temporary-directory-...` comment; the two `tests/runtime` cases | Sonnet |
| P3 F: currentPath throws | `os.maxon` Windows `osCurrentPath`; `posix.maxon` `osCurrentPath`; `runtime_entries.tsv` and `builtins_library.tsv` (its rows); `interp/os.maxon` `entryOsCurrentPath`, `interp/*.maxtest` naming it; `Directory.maxon` `currentPath`; `PidSpace.maxon`; every caller in `maxon-bin/` and `tools/`; the specs, tests and docs that call it | Sonnet (mechanical, wide) |
| P4 G, H: the environment | `environment.maxon`; the readers in `subprocess.maxon` (3199, 3334), `linux_reaper.maxon`, `macos_anchor.maxon`, `startroles.maxon`, `Process.maxon` (runtime) 509, `affinity`, `sched`, `schedtrace` reads; `os.maxon` Windows environment reads (834-922); the tables' environment rows; `interp/environment.maxon`, `interp/os.maxon` `entryOsEnvironmentEntry`; `stdlib/system/process/Process.maxon` `currentEnvironmentEntries`; the tests of G and H | Opus |
| P5 I: Linux resolve | `linux.maxon` `directoryResolve` (and `procFdLinkOf` if nothing else uses it); `specs/filepath-resolved-physically.md` | Sonnet |

Dependencies: none between pieces; P3 and P5's removed-directory cases share a shape, not code. The interpreter's
`interp/os.maxon` is touched by P3 and P4 in different functions.

Diagnostics rows: none. Runtime-entry/abi rows: `abi.tsv` `SetFileInformationByHandle`, `GetFileInformationByHandleEx`;
`runtime_entries.tsv` `osCurrentPath` (error address), `osEnvironmentEntries` (replaces `osEnvironmentEntry`);
`builtins_library.tsv` `directoryCurrentPath` (error column, `PathResolveError`), `osEnvironmentEntries` (error column).
Any other table keyed by runtime entry names (the machine model's handlers, `tools/dupes/runtime.txt`) follows the rows.

Seed wall: only F. `maxon-bin/` and `tools/gate/` (with `replay/line.maxon`'s copies) take the one `#if bootstrap(true)`
helper per tree described in F; nothing else in this task changes an API the seed's library has (H keeps
`currentEnvironmentEntries`' signature; D, A, B, C change behaviour only).

Docs (the sources; then `node website/scripts/sync-docs.mjs`): `docs/STDLIB_REFERENCE.md` 1785 (File.exists), 1805-1823
(info and the link rule: a reparse point that is no link is reported as itself), 2186-2196 (Directory.exists/isDirectory
follow links; temporary; currentPath throws `PathResolveError`), 2894-2912 (environment entries); `docs/CLI_REFERENCE.md` 18
and 1201 (GetTempPath2W, else GetTempPathW); `docs/COMPILER.md` 156, 189; `docs/DIFFERENCES.md` 1073-1077, 1886-1888 (the
store under a lock, freed texts), 2406, 2492; `docs/SUBSET.md` 3437 (the panic); `runtime/README.md` 264.

Release notes owed under `## Unreleased`, each with its `Fix:` (the latest release shipped every one of these surfaces):
1. Windows writes over a hidden or system file succeed and keep its attributes. Fix: none needed; code that relied on the
   refusal checks the attribute itself.
2. Windows `File.createText`/`FileWriter.openNew` at a dangling link throw `alreadyExists`. Fix: delete the link first.
3. Windows `File.info`/`File.mode` of a reparse point that is no link report the point itself (`irregular`); pagefile.sys and
   its kind are read. Fix: none; code that caught `failed` for an alias now gets an answer.
4. Windows `File.exists`, `Directory.exists`, `Directory.isDirectory` follow links: a dangling link is not there. Fix:
   `File.linkMode` to ask about a link itself.
5. `Directory.currentPath()` throws `PathResolveError`. Fix: `try Directory.currentPath() otherwise ...`.
6. An empty Windows command line gives the program's path as its one argument. Fix: none.
7. A Windows program running as SYSTEM gets `C:\Windows\SystemTemp` from `Directory.temporary()`. Fix: none.
8. `FilePath.resolvedPhysically()` on Linux needs no `/proc`, and of a removed working directory throws `notFound`. Fix: none.

needs-approval: none. Everything is inside part 24 as #678 lists it; F's throw and D's Windows meaning are breaks, which the
issue allows with their release notes. The one point past the audit's wording, the cloud-directory kind in C, follows
Go's `IsDir()` and keeps today's answer.
