# `maxon safeffi check` finds a C function that its library does not have

STATUS: LANDED f6162f873c (stage 1: c15d432c)
REV: 1
BASE: eefba00354, tree clean, 2026-12-25

Issue: maxon-lang/maxon#1009 (its specification). Design: [Design-safe-ffi](Design-safe-ffi), 9.1.

## 1. The problem

A program that declares `foreign function MessageBox(...)` in a foreign type of `user32.dll` compiles, and fails at `open` with `symbolNotFound`. `maxon safeffi check` reads the library's file and says so before the program runs, with the nearest names. Today there is no such command.

## 2a. Source facts

- `ast.foreignLibraries` (`maxon-bin/ast/foreign.maxon:158`) gives a type's library names in order, constants followed, with their places. It needs parse and resolve, and an idle `ModuleState` of the declaring module, not `ofProject()`. `ast.bodyOf` tells a C function from the others. The Maxon name is C's name: no syntax renames one.
- E3104 comes from the check (`maxon-bin/check/declare.maxon:1247`), so a foreign type for any target but x64-windows is refused before a library is looked for.
- `maxon check` leaves no `Project` with its caller (`checkPath`, `maxon-bin/driver/driver.maxon:871`). `compileDiscovered` (`maxon-bin/driver/compile.maxon:1010`) does.
- `maxon check` takes `<file|directory>` and requires it. `[<file|dir|target>]` is the form of `lint` (`maxon-bin/commandline/commandline.maxon:245`).
- A verb is declared by `CommandEntry.verbs`, as `profile run` is.
- Field reads: `ByteArray.readWord16/32/64` throw past the end. `elfLoads` and the private `field` of `debugger/image.maxon` are checked, each with an error of its own. `target/bytes.readLittle` and `machoCommandsOf` panic: they read what the compiler made.
- Nothing reads an export table, `.dynsym`, an export trie, an archive, a `.tbd` or a ULEB number yet, and there is no edit distance.
- On Windows the worker searches the program's directory, the system directories, the Windows directory, the current directory and `PATH`, and adds `.dll` to a name without an ending (`docs/LANGUAGE_REFERENCE.md`, "How a Library Is Found").

## 2b. Test facts

- `tests/servers/harness/CommandList.maxon` (`shortCommandList`) and `maxon-bin/commandline/commandline.maxtest` (takers of `--json`, and of `--exit-on-stdin-eof`) hold the roster of commands. The `cli-reference-*` cases ask for a row and each option in `docs/CLI_REFERENCE.md`.
- No binary library is checked in, and `.gitattributes` has no rule for one.
- No test damages a binary from a fixed seed.

## 3. The approach

**Bytes, containers, names, lookup: four layers, each knowing only the one below.**

1. **One checked field reader**, in `target/`, since `objects/` imports `target/` and not the reverse. It reads a number of a width and a byte order, a range and a text that ends, and throws one error with the place in the file. `elfLoads` and `debugger/image.maxon` read through it, in place of their own. The readers that panic stay for the compiler's own images and are not used on a file from outside.
2. **Containers**, in the new `objects/`: the headers and sections of PE and COFF, ELF and Mach-O, universal files, and the members of an archive with their long names. S1 to S3 add contents and relocations here.
3. **Names**, over the containers: one answer for every format, with the format, the processors, the name the file gives itself, its names and the libraries it re-exports. ELF goes by `PT_DYNAMIC` and counts by `DT_HASH` or `DT_GNU_HASH`. A leading underscore of Mach-O and of 32-bit COFF is taken off here.
4. **Lookup**, in one new file of `driver/`: which file answers for a declared library, the verdict for each function, the nearest names, the text and the JSON document. It takes the declared types as data and the target as an argument, so that its tests reach the ELF, Mach-O and `.tbd` paths before a program can.

**What a damaged file cannot do.** Every count is held to the bytes that are left before anything is allocated or walked. A node of an export trie is visited once. Many entries may point at one long text, so names can outgrow the file though each read is in bounds: their total is held to a fixed multiple of the file's size, past which the file is refused as damaged.

**The program** is compiled as `maxon check` compiles it, by the path that leaves the project with the caller. An error there is printed as `check` prints it, and no library is read.

**Refused alternatives**

- To load the library and ask the system: it runs the library's code, and only for the host.
- A reader for each format that goes from bytes to names in one piece: S1 to S3 would write the containers again.
- To read the names straight from the parse, past the check's errors: the command would then answer for programs that do not compile.
- To extend the helpers that panic with a checked mode: two behaviours behind one name.

## 4. Files

- **Landing 1:** `maxon-bin/objects/` (new, with tests), `maxon-bin/target/` (the field reader; `elf.maxon`), `maxon-bin/debugger/image.maxon`, the libraries with their C sources under `tests/support/objects/`, `.gitattributes`, `docs/COMPILER.md`.
- **Landing 2:** one new file of `maxon-bin/driver/` and its tests, `driver.maxon`, `compile.maxon` where the project is handed out, `commandline/`, `tests/servers/cli/`, `tests/servers/harness/CommandList.maxon`, `docs/CLI_REFERENCE.md`, `docs/LANGUAGE_REFERENCE.md`, `docs/COMPILER.md`, the site.

Nothing in `runtime/`, `stdlib/`, `backend/`, `ir/`, `check/`, `syntax/` or `ast/`.

## 5. Obligations

No diagnostic code, since the command's own errors are the driver's. No release note: a new command breaks nothing. The documents above, then `gate site`. The seed compiles all of it. The duplication ledger.

## 6. Acceptance

The issue's table. All are red today because the command and the module do not exist.

| Case | Where | Before foreign types come to Linux |
|---|---|---|
| 1, 2, 5, 6, 7, 8, 10, 12 | `tests/servers/cli/`, for x64-windows with `--library=` on every host; 1 and 2 with the system's own libraries on Windows | whole |
| 3 | `tests/servers/cli/`, and the lookup's own test with a checked-in ELF library | the command gives E3104, as the issue says; the lookup's test finds the one and gives the nearest names of the other |
| 4, 11 | `maxon-bin/objects/` | whole |
| 9 | `tests/servers/cli/`, and the lookup's own test for two targets | x64-windows asks for its library, x64-linux gives E3104; the lookup's test asks for each target's own |

Added: a 32-bit PE library, since the issue reads both widths; names that outgrow the file; a trie that points into itself; an ELF file without section headers.

## 7. Staging

Two landings, by the maintainer's side: the module with its readers, then the command.

## 8. Settled at the approval: yes to all three. A name that ends in a dot gets no .dll

1. Cases 3 and 9 as in the table of section 6.
2. The source argument is optional and may name a target of the driver file, as `lint` takes it. The issue shows this form and also says "as `maxon check`", which takes neither.
3. On Windows a declared name without an ending gets `.dll` before it is looked for, as the worker does it. The issue does not say so.

## 9. Amendments

None.
