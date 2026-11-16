# Design: hashing

STATUS: accepted. The seeded runtime, tiers, variables, harness seeding and SHA-256 digests are on a branch that lands under rulings 1–10. Ruling 11 (Go's model, 2026-11-16) replaces the hash surface that branch ships; its work is planned as #107, #108, #109, #79 and #110, not started.

The rulings are on [the design issue](https://github.com/maxon-lang/maxon/issues/78).

## The needs

| Need | Function | Lives |
|------|----------|-------|
| `Map` and `Set` keys | the compiler's structural hash, under the table's own seed | inside one table, never observable |
| A hash the program computes | `Hasher`, from a `HashSeed` (a fresh random one by default) | beside its seed, on one tier |
| Anything that crosses a process, host or file | SHA-256, truncated where short | anywhere |

## Keys

`Hashable` is granted by the compiler, never implemented, and has no member a program can write or call. These types have it:

- every integer and `bits` type, `bool`, `float`, `Character`, `String`, and a payload-free enum;
- `Array with E` when `E` is `Hashable`;
- a record, or a union with payloads, that declares `implements Hashable`, declares no `equals`, and whose every field or payload is `Hashable`.

For such a record, the compiler grants `equals` and the hash from one walk, so they cannot disagree.

A type with its own `equals` is not a key. Key it by a `Hashable` value holding exactly what its equality compares: `FilePath` is keyed by `FilePathKey`, its comparison spelling. `0.0` and `-0.0` hash alike, and a NaN key is never found.

## The seed

A process draws a secret from the operating system before `main`. Each table draws its own seed from it when the table is created, and a clone keeps its source's seed. No API returns a table's seed or a key's hash.

`Hasher` folds from a `HashSeed`: a fresh `HashSeed.random()` unless the program passes its own. A program passes its own seed to reproduce or store a fold; `toBytes` and `fromBytes` let it keep the seed beside its digests. The compiler's library cache does this.

## Tiers

| Tier | Where | Function |
|------|-------|----------|
| `aes` | a CPU with AES instructions | AES rounds |
| `software` | every host; the only tier on `wasm32-wasi` | a multiply fold, the same digest on every target |

A digest depends on the seed, the steps and the tier. A third tier needs a supported class of hosts that has its instructions and lacks AES.

## Iteration order

`Map` and `Set` iterate in table order, which is unspecified and differs between runs, and between two tables holding the same keys. A program that needs an order sorts.

## The variables

| Variable | Value | A bad value |
|----------|-------|-------------|
| `MAXON_HASH_SEED` | 16 hexadecimal digits | ends the program before `main` with exit 1, naming the value |
| `MAXON_HASH_TIER` | `aes` or `software` | the same, and also for a tier the host lacks |

A run is reproduced by its seed and its tier together.

Both variables are read by the hash runtime, which a program contains only when it hashes. Such a program validates both before `main`; a program that hashes nothing does not read them and runs whatever they hold (ruling 5a).

A pinned seed is not a secret: it stays in the environment, the program can read it, and child processes inherit it. A process running under a pin has no collision resistance against anyone who knows the pin, so a deployed program is not pinned. Under a pin, the n-th table created and the n-th `HashSeed.random()` get the same seeds on every run. How a pin maps to those seeds is unspecified beyond "same seed, tier and program, same hashes" (ruling 8b).

## Tests

A suite run is never pinned. `spec-test` and `maxon test` draw one seed per run, pass it to every program that does not pin its own, and print the seed and the tier with every failure.

A pin belongs to:

- a spec case: `<!-- env: MAXON_HASH_SEED=... -->`;
- a test under `tests/`, for a process the test starts;
- a measurement (`scale-test`, a benchmark);
- reproducing a reported failure.

A case whose expected output depends on a hash value or an iteration order also sets `MAXON_HASH_TIER=software`, the one tier every lane has. A case whose subject is not hashing sorts instead of pinning.

## The compiler

Compiler output is byte-identical under every seed, both the executable and the debug file. Emitters walk registries in name order, never table order, and a `tests/cli` gate builds one program under two seeds and compares the output. Names that reach output (generic instance names, tuple and type-parameter tokens, the build-id) and `--shard` are truncated SHA-256.

## Ruled out

Insertion-ordered `Map` and `Set`; opt-in seeding; FNV-1a or djb2 under any spelling; a hash value in a file, a name or a protocol; a suite-wide seed pin.

Also ruled out (ruling 11): a user-supplied hash in any form; a key with its own `equals`; granting `Hashable` to a record that does not declare it; a process-wide table seed; a public function returning a table's seed or a key's hash.
