# Links in the file system: `Link`, junctions and hard links

STATUS: decided 2026-12-26, not landed. Issue #1101 (`Link` and the deletes); hard links have an issue of their own. Starts after #1094, which changes the same files.

"(probed)" marks what was seen on Windows 11 or Ubuntu 20.04 by calling the system itself, not through Maxon.

## The public calls

| Call | What it does |
|---|---|
| `Link.create(path, target: text, directoryIfMissing: false)` | Makes a symbolic link. Replaces `File.createLink`. The third argument matters only on Windows, for a target that is not there yet. |
| `Link.createJunction(path, target: directory)` | Makes a junction, on Windows. `unsupported` on Linux and macOS, and on a volume that has none (FAT32, exFAT). |
| `Link.target(path)` | The text the link holds. Replaces `File.readLink`. |
| `Link.exists(path)` | Whether the path itself is a link, broken or not. |
| `Link.delete(path)` | Deletes the link, never what it leads to. On anything else `notALink`. |
| `File.delete(path)` | Deletes a file. A link is `isLink`, a directory `isDirectory`. |
| `Directory.delete(path)` | Deletes an empty directory. A link is `isLink`, a file `notADirectory`. |
| `File.createHardLink(path, existing: file)` | Gives a file a second name. |
| `File.isSameFile(first, second)` | Whether two paths are one file. |

New types: `Link`, `LinkError`, `LinkCreateError`, `FileDeleteError`, `FileHardLinkError`. New cases: `DirectoryDeleteError.isLink`, `DirectoryDeleteError.notADirectory`, `FileKind.junction`. Gone: `File.createLink`, `File.readLink`, `FileCreateLinkError`, `FileLinkError`.

Reading and writing through `File` follow links. `File.linkMode` stays on `File`: it answers for any path without following a link.

## The rule behind it

The runtime has ONE classification of an entry: file, directory, link, or mounted volume. Every delete by path asks it, and each entry has at most one type whose `delete` takes it. `File.linkMode` reads its kind from the same place. No other place decides by a reparse tag.

## What is a link

| Thing | Link? | Reason |
|---|---|---|
| Symbolic link | yes | |
| Junction | yes, `FileKind.junction` | It stands for another path. |
| Junction to a drive's root (`\??\C:\`), or to a folder of a volume by GUID | yes | Windows counts neither as a mount point (probed). |
| Volume mounted in a folder: a mount-point tag whose target is exactly a volume's root, `\??\Volume{guid}\` | **no**, `irregular` | It is a mounted drive, as a mount on Linux is. No delete removes one. |
| Hard link | no | A second name of a file. Neither name is "the link", and there is no target to read. |
| Another tag with the name-surrogate bit, WSL's own symlink among them | yes for `exists` and `delete`; `target` is `failed`; kind `irregular` | Windows gives no text for it. |
| OneDrive placeholder, deduplicated file | no | The entry itself, with its content elsewhere. |
| App execution alias, Unix socket | no | No surrogate bit: `File.delete` takes it. |
| `.lnk` shortcut, Finder alias, copy-on-write clone | no | Ordinary files. |
| macOS firmlink, bind mount | no | The system shows a directory. |

## Every call against every entry

| Call | file | directory | link to a file | link or junction to a directory | broken link | loop |
|---|---|---|---|---|---|---|
| `Link.exists` | false | false | true | true | true | true |
| `Link.target` | `notALink` | `notALink` | text | text | text | text |
| `Link.delete` | `notALink` | `notALink` | deleted | deleted | deleted | deleted |
| `Link.create`, `Link.createJunction` at it | `alreadyExists` | same | same | same | same | same |
| `File.delete` | deleted | `isDirectory` | `isLink` | `isLink` | `isLink` | `isLink` |
| `Directory.delete` | `notADirectory` | deleted, or `notEmpty` | `isLink` | `isLink` | `isLink` | `isLink` |
| `File.exists` | true | true | true | true | false | false |
| `Directory.exists` | false | true | false | true | false | false |
| `File.linkMode` | `regular` | `directory` | `symbolicLink` | `symbolicLink` or `junction` | `symbolicLink` | `symbolicLink` |

`File.info`, `mode`, `setTimes`, `rename`, `writeText`, `createText`, `replace`, `Directory.removeTree` and `removeContents` keep their answers, with one change: a volume mounted inside a tree stays and is answered as not removed.

A mounted volume: `Link.exists` false, `Link.target` and `Link.delete` `notALink`, `File.delete` `isDirectory`, `Directory.delete` `deleteFailed`.

A path that ends in a separator names the directory it leads to:

| Call | `dir/` | `link/` to a directory | `file/`, `broken/` |
|---|---|---|---|
| `Link.exists` | false | false | false |
| `Link.target`, `Link.delete` | `notALink` | `notALink` | `notFound` |
| `File.delete` | `isDirectory` | `isDirectory` | `notFound` |
| `Directory.delete` | deleted | `deleteFailed` | `notFound` |

So `isLink` always means that `Link.delete` of the same path takes the entry. A path below a link follows the link; only the last part is judged. Without permission `exists` is false, `Directory.delete` is `deleteFailed`, the others are `accessDenied`.

## `Link` in detail

- **`create`** stores the text as given; on Windows `/` becomes `\`. The Windows kind (file or directory) is what the target is now. `directoryIfMissing` counts only where nothing is there or it cannot be looked at. A missing target is no error. A refused privilege is `notPermitted`; it never makes a junction instead.
- **`createJunction`** takes a `FilePath`. A junction can hold only a full path to a directory on a local drive, so a relative path, a network path, an existing entry that is no directory, and the root of a volume by GUID (which would mount it) are `invalidTarget`. The directory need not exist. It needs no privilege. The directory made to carry the junction is removed when the junction cannot be written, so a failure leaves nothing.
- **`target`** gives a `String`, one step. A relative text is read from the link's own directory. The whole way is `FilePath.resolvedPhysically()`. On Windows an absolute text comes without `\??\`; a text by volume GUID becomes `\\?\Volume{…}\…`, which can be opened, where it is `\??\Volume{…}\…` today.
- `Link` is a plain type with static functions. A program's own type `Link` keeps working.

## Hard links

- `existing` follows a symbolic link on every system: `linkat` with `AT_SYMLINK_FOLLOW` on Linux and macOS; on Windows the name is made through a handle opened following links (probed). The plain calls differ between the systems.
- A directory is `isDirectory`, another volume `otherVolume`, a taken name `alreadyExists`, a file system without hard links `unsupported`. Linux's EPERM means three things, so a look tells them apart.
- `isSameFile` holds both files open while it compares their identities, the 128-bit one first on Windows.
- The number of names is not offered: nothing uses it.

## Errors

- `LinkError` (`target`, `delete`): `notFound`, `accessDenied`, `notALink`, `busy`, `failed`.
- `LinkCreateError` (`create`, `createJunction`): the seven cases of `FileCreateLinkError`.
- `FileDeleteError`: `notFound`, `accessDenied`, `busy`, `isLink`, `isDirectory`, `failed`. It is a type of its own because `FileAccessError` is what reads throw, and a read never fails with `isLink`.
- `FileHardLinkError`: `notFound`, `accessDenied`, `alreadyExists`, `isDirectory`, `otherVolume`, `unsupported`, `notPermitted`, `failed`.
- Each has `failure()`; a wrong kind is `FileFailure.failed`.

## Races

- **Windows deletes:** none, the entry is judged and deleted by one handle. Where its attributes cannot be read, a handle opened only for deletion still reads the link's data (probed), and the classification uses it.
- **`Directory.delete` on Linux and macOS:** none, the system refuses a link itself.
- **`File.delete` on Linux and macOS:** a look, then the delete. Worst case: a link put there in between is deleted, never its target.
- **`Link.delete` on Linux and macOS:** worst case, a file put at that name in between is deleted. No system call prevents it, and the reference says so.

## Trees, entries moved aside, archives

- `removeTree` uses a call of the library's own that deletes a file or a link in one step.
- A replace that moves a link aside must delete it by that same call: `File.delete` would refuse it and leave a stray link in silence.
- Unpacking an archive keeps the held directory. Creating one reads links with `Link.target`; a junction is refused by name, since its full path means nothing in an archive. Hard links in an archive stay copies.

## wasm32-wasi

Every new call is refused at compile time (E3104).

## The plan

1. **Junctions and mounted volumes are told apart:** the one classification, `FileKind.junction`, the volume GUID text. Tests: `a-junction-is-told-from-a-mounted-volume`, `a-junction-to-a-drive-root-is-a-junction`, `a-target-by-volume-guid-can-be-opened`, `remove-tree-leaves-a-mounted-volume-and-answers-it`, `an-entry-whose-attributes-are-refused-is-still-classified`.
2. **`Link`, and the deletes that refuse links,** in one commit, since the refusal and the callers that rely on the old answer cannot be split. Tests: `each-kind-of-entry-has-one-type-whose-delete-takes-it` (the tables above, on each system and in the interpreter's model), `link-delete-leaves-what-the-link-leads-to`, `link-exists-of-a-broken-link-and-of-a-loop`, `a-path-that-ends-in-a-separator-is-no-link`, `link-create-of-a-missing-directory-works-once-it-is-made`, `link-create-without-the-privilege-is-not-permitted`, `a-junction-is-made-read-and-deleted`, `a-junction-refuses-a-target-it-cannot-hold`, `a-junction-that-cannot-be-written-leaves-nothing`, `replacing-a-link-leaves-nothing-aside`, `remove-tree-removes-each-kind-of-link-as-one-entry`, `link-is-refused-where-there-is-no-link-call`. Specs that pin the old answers are rewritten, not dropped.
3. **Hard links,** last.

The compiler and the tools compile against the seed's library: a use of a new name there stands beside the seed's spelling under `#if bootstrap(true)` until the next seed.

**Release note:** `Link` handles links in the file system. `File.delete` deletes only files and `Directory.delete` only empty directories: a link is refused as `isLink`. `File.delete` throws `FileDeleteError`, and a directory there is `isDirectory`, not `accessDenied`. A file given to `Directory.delete` is `notADirectory`, not `deleteFailed`. `File.linkMode` of a junction is `FileKind.junction`, not `irregular`. *Fix:* delete a link with `Link.delete(path)`, read one with `Link.target(path)`, catch `LinkError`, and add the new cases to each `match`.

## Not verified

macOS (from its manual page); a network share, ReFS, FAT, WSL's own symlinks, a real OneDrive placeholder, a process without Developer Mode; that a mounted volume's stored text is always exactly `\??\Volume{guid}\`; that a junction may be made on ReFS. The task probes what it relies on.
