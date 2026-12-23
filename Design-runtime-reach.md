# A program holds only the parts of the runtime it can reach

STATUS: APPROVED 2026-12-23
REV:    1
BASE:   3f39b225, tree clean, 2026-12-23

Issue: maxon-lang/maxon#903.

## 1. The problem

`function main() returns ExitCode`, `print("Hello, world!\n")`, `return 0`, built with `--no-debug-info`, is 1.4 to 7.5 times as
large as with 0.6.0. It should hold what a program that prints and exits can reach, and nothing more.

## 2a. Source facts

Measured on the linked images: the direct code references between the symbols of `--emit-map`, which reach every symbol of each map.
Code bytes; the last three columns are cuts simulated on that graph, not builds.

| target | 0.6.0 | today | A | A+B | A+B+C |
|---|---|---|---|---|---|
| x64-windows | 2,275 | 42,462 | 42,462 | 20,222 | 20,222 |
| x64-linux | 16,291 | 64,606 | 28,926 | 26,750 | 7,022 |
| arm64-linux | not measured | 76,072 | 31,592 | 28,968 | 7,672 |
| arm64-macos | 18,604 | 61,736 | 33,512 | 30,888 | 9,480 |

- **A. A start role held by every image.** `rt.entry` -> `rt.mainAlone` -> `aloneAtStart` -> `reaperAtStart` -> on Linux
  `serveLaunch` and `serveLaunchAsk` (WSL's launcher and its asker), on macOS `serveAnchor`. Each brings the walk and the end of a
  process tree. The Linux run's reaper (`serveRun`) is already a link option (`maxon-bin/ir/linkswaps.maxon`, `linkOptions`), with
  the witness `rt.startRequest`.
- **B. The heap through a panic's text.** `write` -> `writeStandardBytes` -> `standardSlot`, whose panic interpolates a number
  (`runtime/output.maxon`), so it joins a String and links the allocator.
- **C. The heap through a struct sigaction.** `write` -> `endOnBrokenStandardStream` -> `dieOfSignal` -> `setAction`
  (`runtime/posix.maxon`), which allocates the struct.
- Windows' remaining 20 KB is reached at run time only: the fault handlers, the console's UTF-16 way, `MAXON_WER`.
- `Wsl.maxonRun` starts the program's own image as its launcher; its callers are the driver's runner, the gate's and `tools/bench.ps1`.
- A Linux image without the reaper ignores the reserved marker `maxon-reaper` and runs `main` (run: it prints the greeting, exit 0).

## 2b. Spec-surface facts

The launcher: `specs/subprocess.md` (the `atExit` case) and `tests/library/wsl-*`, which run the launch line on Linux with their own
image. The driver's side: `runners.maxtest`. The swaps:
`tests/runtime/the-functions-a-link-may-replace-are-never-copied-into-their-callers.maxon`. No case names the parts of a link.

## 3. The approach

The existing link option (a witness, and substitutes until the live code reaches it) decides A. No new mechanism, no change to the linker.

1. **WSL's launcher is a program of its own.** A new door, `Wsl.serveLaunch()`, reaches a witness that takes the launcher into an
   image. `Wsl.maxonRun` takes the launcher's path beside the program's. The driver and the gate build one launcher for a run.
2. **The macOS anchor** is an option with the witness `rt.startRequest`, as `serveRun` is: only a start of a run starts one.
3. **A reserved marker for a role that the image does not have is refused** with exit code 127 and a message, on Linux and macOS.
4. **An interpolated panic in the runtime's own source is lowered to writes of its parts**, evaluated first, with no String and no
   heap. It covers every such panic, and the next one.
5. `setAction` and its two siblings take a frame buffer.

Refused: linking the launcher into what the runner runs (a test's image would differ from `maxon build`'s); a trimmed launcher in
every image (still an unconditional root); embedding or shipping a prebuilt launcher (one build of two targets, or drift from the
runtime); a `check runtime` rule against interpolated panics (each value-returning site would need an invented result).

## 4. Blast radius

`runtime/` linux_reaper, macos_anchor, wasi, output, posix, interrupts, Process; `maxon-bin/ir` linkswaps, lower_expr, joins,
runtime_entries.tsv; `maxon-bin/ast/builtins_library.tsv`; the interpreter's entries; `stdlib/system/subprocess/Wsl.maxon`;
`maxon-bin/driver` targets, launch, test, hostcaps; `tools/gate/suites` steps, suites, debuginfo; `tools/bench.ps1`; tests and docs.
Not touched: the linker, units, spans, place data, sidecar, register allocator, spiller.

## 5. Obligations

An arm on each target; generated files by `gate generate`; `STDLIB_REFERENCE`, `CLI_REFERENCE`, `COMPILER`, `DIFFERENCES`,
`runtime/README`. `maxon-bin/` and `tools/gate/` keep the seed's spelling under `bootstrap(true)`; the gate's branch passes the
launch line itself, since it runs images made by the tree's compiler.

## 6. Acceptance

| case | red today because |
|---|---|
| hello world for each of the four native targets: the runtime parts in its map (not each function) equal a checked-in list | the heap is in all four, the launcher or the anchor in three |
| Linux: a program that calls `Wsl.serveLaunch()` has the launcher; one that starts a child has the reaper and no launcher | there is no door, and every image has the launcher |
| macOS: a program that starts a child has the anchor, hello world does not | hello world has it |
| hello world started with each reserved marker exits 127, names it and prints no greeting | on Linux the reaper's marker runs `main` |
| a runtime panic with a number keeps its text and joins no String | it joins on the heap |

The existing launcher, reaper and anchor cases hold their behaviour.

## 7. Staging

ONE landing.

## 8. Open questions

None. The change to `Wsl.maxonRun` is approved: a caller builds one more file, the launcher. 0.7.0 ships the earlier signature, so
the change owes its entry under `## Unreleased` with the `Fix:`.

