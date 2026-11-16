
# A commit the pinned seed refuses lands from a branch: CI freezes, proves and publishes its seed before main moves

STATUS: APPROVED WITH AMENDMENTS (REV 2 owed) — see the 2026-11-16 ruling on maxon-lang/maxon#80
REV:    1
BASE:   997636dfb662, tree clean, 2026-11-16

Issue: [maxon-lang/maxon#80](https://github.com/maxon-lang/maxon/issues/80).

## 1. The problem

Today a commit the pinned seed refuses (E2015, E3004, a new language form, E3092) reaches `main` only through `scripts/pin-seed.sh`. That script runs on a machine that can create a GitHub release, push a tag, push `main`, and reach WSL and the shared Mac to prove lanes. A session that can push only its own branch can do none of that, so it cannot land such a commit at all.

What proves it fixed: a seed-pinning change, pushed to a branch, lands on `main` with a new `seed-*` pre-release pinned in `scripts/seed-tag`, with no step run anywhere but GitHub Actions. A run that fails after publishing leaves no `seed-*` release or tag behind and does not move `main`.

## 2a. Source facts

- `scripts/pin-seed.sh` (565 lines) does these steps in order: `require_rebased` (`origin/main` is an ancestor of `HEAD`), `require_pin_file_unchanged`, `require_unpublished`, `plan_proofs`, `freeze-seed.sh`, `push_tag` if the Mac proves, `prove_lane` for each reachable lane, `require_still_unpublished`, `publish_seed`, `require_fetchable`, `commit_pin`, `push_pin`. Its `retract` trap undoes the pin commit, deletes the local tag, and deletes the release and remote tag. It does neither when the remote `main` may already hold the pin. About 250 of its lines reach WSL and the shared Mac (`select_lane_runner`, `mac_host_answers`, `prove_on_mac`, `await_mac_job`, `run_bounded`).
- `scripts/freeze-seed.sh` cross-builds all four native targets with the slot compiler `maxon-bin/.maxon/maxon` (`maxon run build --target=<t> --output=<stage>/maxon`). It writes the archives, `SHA256SUMS` and `NOTES.md` to `temp/seed/dist/`. It refuses an uncommitted change under `maxon-bin/`, `stdlib/` and `runtime/`, and a slot older than any of their sources. The tag is `seed-<date>-<first 12 of HEAD>`.
- `scripts/lib/seed.sh` creates, deletes and downloads seed releases. All of it is REST through `gh api`, with no GraphQL. `seed_release_create` requires the tag to exist on the remote before it creates the release.
- `scripts/fetch-seed.sh TAG LANE --from=DIR` installs a frozen seed from local archives, checked against `SHA256SUMS`. A proof runs this and then one `build maxon-bin` with the result.
- `scripts/build-from-seed.sh`: the seed builds `C1`, then `MAXON_SECOND_STAGE=1 C1 run build` builds `C2` into the slot.
- `.github/workflows/ci.yml` runs on `push: main`, `pull_request` and `workflow_dispatch`, not on a branch push. It reads its lanes from `maxon-bin/targets.tsv` through `scripts/targets/matrix.sh json native`: x64-windows on `windows-latest`, x64-linux on `ubuntu-latest`, arm64-macos on `macos-15`, arm64-linux on `ubuntu-24.04-arm`. Its `build` job's seed and build steps are the shape a proof job reuses.
- Repository rules: `main` has no branch protection. The one ruleset, "Release tags", covers `refs/tags/v*` only (no update, deletion or non-fast-forward), so `seed-*` tags are unprotected.
- ⚠ A push or release made with `GITHUB_TOKEN` starts no other workflow. `ci.yml`, `docker.yml`, `homebrew.yml`, `install-script.yml` and `website.yml` all run on `push: main`.
- `docker.yml`, `homebrew.yml`, `vscode-extension.yml` and `website.yml` run on `release: published`. A seed release created with `GITHUB_TOKEN` therefore starts none of them, which is what a seed wants.

## 2b. Spec-surface facts

No spec covers this. Every file in the change is a workflow, a shell script or prose under `docs/`. `specs/` and `tests/` read none of them, except that `tests/targets` reads workflows to check that their lanes match `targets.tsv`. The new workflow reads its lanes through `matrix.sh` as `ci.yml` does, so that gate holds. The acceptance is a run of the workflow itself (§6).

## 3. The approach

A new workflow, `.github/workflows/land.yml`, lands a branch on `main`. Each open point is settled below.

**Bootstrap: the branch carries its own bootstrap chain.** The pinned seed refuses the landing tree by definition. The only compiler that accepts it is one built from an intermediate tree: for example, the compiler that adds an intrinsic, before the compiler's own source uses it. The author already builds that tree locally to get a working slot. Today it is never committed, so a seed frozen from the slot cannot be reproduced from commits. In the new design, the branch's commits since `main` form the chain.

- The pinned seed builds the first commit. The compiler built from each commit builds the next. Each step is `build-from-seed.sh`'s two-stage build, `C1` then `C2`, so a runtime change gets its second self-compile.
- The last commit's tree is the landing tree.
- The chain's commits do not reach `main`, because each of them is refused by the seed `main` would pin at that point. The workflow lands one commit `S`: the last commit's tree and message, with `origin/main` as its parent. It freezes from `S` and pushes `S` and the pin commit.
- The rule covers every kind of seed-pinning change: a new intrinsic used in the compiler's own source, a `__Managed*` entry, a language form, a widened tier. Where the change takes several intermediate trees, the chain has several commits.
- A branch with one commit that the pinned seed refuses fails with an error. The error names the refused commit and the fix: commit the intermediate tree that the pinned seed accepts before it.

**Trigger, and who may start it.** Two triggers, both explicit:
- A `push` to any branch whose head commit carries the trailer `Land: main`. A session that can only push its branch lands by pushing.
- A `workflow_dispatch` with a `branch` input, for a re-run and for anyone who would rather click.

A bare branch push never lands, because work in progress gets pushed too. Starting the workflow takes the same access either way: a push to this repository or a dispatch both need write access, and a fork's push runs nothing here. One `concurrency` group, `land-main`, with no cancelling, so two lands never race for `main`.

**Permissions.** The jobs get `contents: write`, and the rest stay `contents: read`. That needs no change to repository rules: `main` is unprotected and `seed-*` tags fall outside the `v*` ruleset.

- `GITHUB_TOKEN` creates the seed tag and the release. This is deliberate, because a release it creates starts none of the `release: published` workflows.
- The push to `main` cannot use `GITHUB_TOKEN`, because that push would start none of the `push: main` workflows and `main` would go untested. It uses a new repository secret, `LAND_TOKEN`: a fine-grained token, or a GitHub App installation token, with `contents: write` on this repository alone. If the secret is missing, the run fails before it publishes anything and names the secret. `docs/RELEASING.md`'s "Repository secrets" table gains the row.
- ⚠ The user creates the secret. If the repository's default workflow permissions are restricted at the organization level, the user also allows job-level `contents: write`.

**Ordinary commits: yes, the same workflow lands them.** A branch with one commit that the pinned seed accepts (`build-from-seed.sh` passes) is fast-forwarded onto `main` as that commit, unchanged, with no freeze. A session that can push only its branch has no other way to land anything, and the seed chain is the one check that keeps a refused commit off `main`. The rules by branch shape:
- One commit the seed accepts: an ordinary land.
- More than one commit: a seed-pinning chain.
- One commit the seed refuses: the error above.

**`scripts/pin-seed.sh` becomes a thin wrapper.** It checks that `HEAD` is a branch pushed to `origin` and dispatches `land.yml` on it with `gh api` (REST), then follows the run to its end. The local freeze, proofs, publishing and retraction are deleted, about 500 lines including all of its Mac and WSL code. There is one procedure: every seed is frozen in CI from commits and proved on real runners, so it is reproducible from what `main` holds. In-flight lands keep today's script until this commit lands. Afterwards they push their intermediate tree as a commit first, which is the price of a reproducible seed.

**The workflow's jobs:**
1. **plan** (ubuntu-latest). Fetch `main` and the branch, check that `origin/main` is an ancestor of the head, and read the commit count. Check that `LAND_TOKEN` exists. Fetch the pinned seed, then:
   - For one commit: `build-from-seed.sh` decides between an ordinary land and the error.
   - For a chain: walk it, and create `S`. Carry `S` to later jobs as a git bundle artifact, and compute the tag `seed-<today>-<first 12 of S>`. Refuse a tag or release that already exists.
2. **freeze** (ubuntu-latest, chain only). Check out `S` and walk the chain again to get the slot, or reuse the slot artifact from **plan**. Run `freeze-seed.sh` and upload `temp/seed/dist/` as an artifact.
3. **prove** (the native matrix from `matrix.sh`, chain only). Check out `S` from the bundle. `fetch-seed.sh <tag> <lane> --from=<dist>`, then one `build maxon-bin` with the frozen seed. This is the proof `pin-seed.sh` runs today, on every lane, with no lane left to judgement. "Which lanes to prove" is deleted from `docs/RELEASING.md`.
4. **publish** (chain only, after every proof is green). Push the tag on `S` and create the pre-release with `seed_release_create`. Check that every target fetches back with `fetch-seed.sh`. Commit the pin as `The tree is built with <tag>, frozen from <S>`.
5. **land**. Push `S` and the pin commit, or the ordinary commit, to `main` with `LAND_TOKEN` in one non-force push. If `main` moved since **plan**, the push is rejected and the run fails.
6. **retract** (`if: failure()`, chain only). If `origin/main` does not contain the pin commit, delete the release and the `seed-*` tag that this run created, and only that run's: the tag must point at `S`. The release's id comes from the publish job's output. If `main` holds the pin, retract nothing.

The steps that more than one job runs (finding the run's tag, deleting the release) live in `scripts/lib/seed.sh`. The steps of a land live in `scripts/land.sh`, which is new and is called one subcommand per job, so the workflow's YAML holds no logic.

**Alternatives rejected:**
- *The author uploads their slot compiler as the bootstrap.* A session limited to its branch has no upload path, and a binary nobody can rebuild from commits is exactly the non-reproducible seed this design removes.
- *Land the chain's commits as they are.* `main` would then hold commits its own pinned seed refuses, which breaks bisecting and the rule that a commit and its seed travel together.
- *Bootstrap commits on a separate ref, or named in a trailer.* A session can push only its own branch, and a squash of one branch does the same job with less to keep consistent.
- *Every branch push starts a land.* That would land work in progress.
- *Push `main` with `GITHUB_TOKEN`, then dispatch `ci.yml`.* That would run five workflows ignoring their path filters, and `docker.yml`'s and `homebrew.yml`'s dispatch semantics differ from a push.
- *Keep `pin-seed.sh` as a second, local route.* That would leave two procedures, and the local one freezes an unreproducible slot.

## 4. Blast radius

- `.github/workflows/land.yml`: new.
- `scripts/land.sh`: new, the plan, chain, squash, check and retract steps.
- `scripts/pin-seed.sh`: reduced to the dispatch wrapper.
- `scripts/lib/seed.sh`: the shared tag and release helpers.
- `scripts/freeze-seed.sh` and `scripts/fetch-seed.sh`: header comments that name `pin-seed.sh` as the publisher.
- `scripts/build-from-seed.sh`: a header comment that says how a refused commit lands. Outside the assigned area, so I will send a PROGRESS before editing it.
- `docs/RELEASING.md`: the seed sections and the "Repository secrets" table.
- The `compiler-workflow` skill's `pin-seed.sh` paragraph, and the AGENTS and skill mentions of `pin-seed.sh` (`/land`, `/plan-and-land`). Also outside the area; I will grep and send a PROGRESS.
- `ci.yml` is not edited. It starts from the pin as it does today.

One implementer.

## 5. Obligations

- No compiler, emitted runtime, target arm or error code is touched.
- The documentation source is `docs/RELEASING.md`, followed by `node website/scripts/sync-docs.mjs` if a page is generated from it.
- Not a breaking change to Maxon source, so no `RELEASE_NOTES.md` entry.
- `tests/targets`, filtered, if it scans workflows for lanes.

## 6. Candidate acceptance

A workflow is accepted by running it, which is the issue's "done when":

1. **Ordinary land.** Push a one-commit branch the pinned seed accepts, with `Land: main`. `main` fast-forwards to it, and no release appears.
2. **Refused single commit.** The run fails at **plan** with the error that names the missing bootstrap commit. Nothing is published.
3. **Chain land.** Push a two-commit branch: a seed-accepted intermediate, then the commit it alone builds. A new `seed-*` pre-release appears, proved on all four lanes, and `main` gains `S` and the pin. CI on `main` runs from the new seed.
4. **Retraction.** Run 3's shape with `main` moved between **plan** and **land**, or with a proof made to fail. The run fails, and no `seed-*` release or tag of that run remains.

Each of these is red today because `land.yml` does not exist. Runs 1, 3 and 4 move `main` or publish a release, so they are run with the orchestrator's go-ahead and the user's `LAND_TOKEN`. Run 3 needs a real seed-pinning change: the next one queued, such as an in-flight land, is the natural first user. Before that, a `workflow_dispatch` dry-run input stops before **publish** and proves the plan, chain, freeze and prove jobs without side effects.

## 7. Staging

ONE `/land`.

## 8. Open questions (what approval is asked for)

1. The bootstrap chain, with one squashed commit landed.
2. The trigger: the `Land: main` trailer plus dispatch.
3. A new `LAND_TOKEN` secret, created by the user, for the push to `main`.
4. The same workflow lands ordinary one-commit branches.
5. `pin-seed.sh` becomes the dispatch wrapper, with the local publishing route deleted.

## 9. Amendments

None.

