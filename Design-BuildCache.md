# Design: the build cache

Status: T1 of maxon-lang/maxon#725 LANDED 0b5d26dc (lineages and a directory for each compiler identity, on the file-per-entry store).
T2 LANDED cfc7cc0f (the segment store: a `.seg` and its `.idx` per writing process, merged indexes, copy-forward, `maxon cache records`).
T3 (the 10 GiB bound, the segment trim and the per-identity report) builds on the segment store.

## Why it grew

Every key, and every slot, holds the identity of the compiler that made it: its build ID, the digest of the whole executable,
which carries the commit and date defines. Every edit of `maxon-bin/` and every commit or rebase a landing makes gives new
identities (the gate's C1 and C2), and each writes a full set of maxon-bin's modules, and of the runtime and library modules it
reaches, once per configuration (the self-build, `maxon test` with tests kept, debug info, the lint tier, `--verify-ir`). Nothing
bounded the cache but age (five days), and nothing knew when a compiler had been superseded: under two agents landing compiler
changes the cache grew by 66-97 GB a day.

## The layout

    <root>/maxon/modules/
        trim.txt                              the stamp of the trims (one per root)
        <identity>/                           32 hex digits: one compiler's entries, checked states, summaries, names indexes
        lineages/<digest of path>.lineage     one record per compiler executable path
        holders/<identity>-<space>-<pid>-held one per process that uses an identity

A compile reads and writes only `modules/<its identity>/`. The commit define stays in the identity.

## Lineages

A lineage is a compiler's executable path. Its record, `lineages/<digest of the path>.lineage`, holds four lines: the magic
`maxon compiler lineage 1`, the identity the compiler there last ran, the writer's clock in nanoseconds (which orders records
written in one second), and the path.

- A compile whose lineage's record names its identity rewrites the record at most once an hour (the cache's refresh rule), so the
  lineages in use stay the newest.
- A compile that starts with another identity (a rebuild at the same path) writes the record anew and **sweeps**:
  1. it keeps the 16 newest records (`mostLineages`) and deletes the older ones;
  2. it deletes the directory of every identity that no kept record names and that no running process holds.
- A compiler that runs from the system's directory of temporary files (the copy a run of `test`, `corpus` or `fuzz` makes of its
  compiler) records no lineage: its identity is its original's, so it would only push real lineages out of the 16.

## Holds: the pid space door

Before it records its lineage, a process holds its identity: an entry `holders/<identity>-<space>-<pid>-held` made through
`stdlib/system/pidspace`'s `ownEntryAfterSweep`, the one door to a name another process may meet. A sweep asks the door, for each
unnamed identity, to remove the holders whose process (of its own pid space) has ended; any holder left is a running process, or
one of another pid space whose end it cannot judge, and the identity stays. So:

- a sweep never deletes the entries of a compiler that another process still runs, whatever its lineage;
- a file another process holds open is asked again for two seconds (`Directory.removeTree` with a busy wait), and whatever stays,
  like a held identity, is the next sweep's: every lineage change of any compiler sweeps every unnamed identity, so a deletion
  that failed once is retried;
- the five-day trim still covers every file of the root, so an identity nobody sweeps (one of another pid space) ages out.

## Departure from Go

Go keys its build cache by the toolchain's content ID too, but never drops a superseded toolchain's entries: they wait for the
five-day trim. Go's age rule assumes a set of keys that stays about the same; a compiler rebuilt hundreds of times a day breaks
that assumption, so maxon drops a superseded identity's entries as soon as its lineage moves on. Prior art: the old compiler's
`discardSupersededLibraryCaches` with `MostLibraryLineages = 16`.

## What T2 and T3 change

- T2 replaces the files of each identity's directory with segments: each writing process appends to a `.seg` and its `.idx` in
  `modules/<identity>/`; a lineage's sweep then deletes a handful of segment files instead of one file per entry.
- T3 bounds the root at 10 GiB, deleting whole segments oldest first, and `maxon cache` reports bytes for each identity and lineage.
