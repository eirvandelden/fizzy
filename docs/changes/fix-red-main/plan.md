# Plan: Make the CI (fork) workflow on main green again

Author: Claude. Status: accepted (2026-12-20). Type: chore. Delivery: autonomous. Codex: no

## Problem

The "CI (fork)" workflow fails on every push to `main` of `eirvandelden/fizzy`. The newest failed run is 49817655308 on `3d42b35ca` (2026-12-16); run 45598153881 on `fac7782ed` (2026-11-25) failed the same way. The last green run on `main` was 42292954169 on 2026-11-06. On 2026-12-16 `main` was rebased onto `upstream/main` and force-pushed, so the SHAs of those older runs are no longer in its history. Nobody can see whether a change on `main` breaks the test suite, because no test runs at all.

Cause, from `gh run view 49817655308 --log-failed`: the "Install system packages" step in `.github/workflows/test.yml` runs `sudo apt-get purge -y mysql-server mysql-server-core`. On the `ubuntu-24.04` runner image (version 20261129.29.1) apt answers `E: Unable to locate package mysql-server-core` and exits with code 100. The MySQL job fails at that step, and the SQLite job is cancelled with it.

How the two pieces collided:

- Fork commit `3d42b35ca` ("Pin the CI runner to ubuntu-24.04") changed `runs-on` from `ubuntu-latest` to `ubuntu-24.04`. Its reason: `ruby/setup-ruby` had no Ruby 3.4.8 build for `ubuntu-26.04`. The repository now uses Ruby 4.0.10 (`.ruby-version`).
- Upstream (`basecamp/fizzy`) added the purge step for the `ubuntu-26.04` image, where the packages are named `mysql-server` and `mysql-server-core` (8.4.13-0ubuntu0.26.04.2). The 24.04 image has no package of that name.
- Upstream "CI (SaaS)" run 49327481659 on `e1768522f` (2026-12-14, `upstream/main` today) uses the same `test.yml` except `runs-on: ubuntu-latest`. It ran on `ubuntu-26.04`, purged both packages, set up Ruby 4.0.10 and passed all four test jobs (OSS and SaaS, SQLite and MySQL).

## Proposed outcome

A push to `main` runs "CI (fork)", and both jobs, "Test (OSS) / Tests (SQLite)" and "Test (OSS) / Tests (MySQL)", install their packages, run the unit and system tests and conclude `success`.

## Affected users and systems

- The "CI (fork)" workflow (`.github/workflows/ci-fork.yml`), which calls the reusable `.github/workflows/test.yml`.
- `test.yml` is also called by "CI (OSS)" and "CI (SaaS)". "CI (OSS)" runs only for pull requests from other repositories. "CI (SaaS)" runs on every push, but it is disabled in the fork (`disabled_manually`).
- Etienne, who relies on a green `main` before deploying the fork.
- The daily "Sync fork with upstream" workflow merges `upstream/main` into the fork's `main`; it failed every day from 2026-12-12 to 2026-12-16, until `main` was rebased by hand, and has passed since 2026-12-17. A fork-only line in `test.yml` is a place where a future upstream change can conflict.

## Constraints

- Fix the cause in code or dependencies. Never skip a test, disable a linter cop or weaken the workflow.
- Adding, removing or major-upgrading a dependency needs Etienne's approval first.
- Keep the fork's `test.yml` as close to upstream's as possible, so the daily merge stays conflict-free.
- Workflow files are deployment-adjacent configuration (playbook rule 13). The brainstorm decision to fix the "CI (fork)" workflow approves this edit to `test.yml` only.

## In scope

- `.github/workflows/test.yml`: the runner image the test jobs use.
- Any further failure that appears once the test steps run again on the branch, fixed at its cause, one commit per cause.
- `Gemfile.lock` and `Gemfile.saas.lock`: jwt 3.2.0 → 3.4.0 and crass 1.0.8 → 1.0.10, the same lines as upstream `890b27030` and `d4bb7a241`. Added during delivery by Etienne's decision (see `## Decisions`).

## Out of scope

- "Build and publish container image to GHCR" (`publish-image.yml`): leave it alone.
- Dependabot workflows and other non-CI failures.
- The `ubuntu-24.04` pins that commit `3d42b35ca` also added to `.github/workflows/ci-checks.yml` and `.github/workflows/dependabot-sync-saas-lockfile.yml`. They are not part of "CI (fork)".
- The "Checks" workflow (`ci-checks.yml`), whose "GitHub Actions audit" (zizmor) job has failed on every fork pull request since 2026-11-02. See `## Flagged concerns`.
- The local macOS toolchain crash described under `## Risks`. Playbook rule 8: report it, never fix it here.

## Acceptance criteria

- After the change, a push of the branch `fix-red-main` runs "CI (fork)", and both "Tests (SQLite)" and "Tests (MySQL)" conclude `success`.
- In both jobs the "Install system packages" step removes `mysql-server` and `mysql-server-core` without an apt error, because the runner is an image that has those packages.
- After Etienne merges, the "CI (fork)" run for the new `main` head concludes `success`. This is a post-merge check, not delivery evidence.
- A local run of the same test commands, in a Linux container on Ruby 4.0.10, passes before the branch is pushed.
- `git diff $(git merge-base HEAD upstream/main) HEAD -- .github/workflows/test.yml` on the branch prints nothing: the fork's test workflow equals the upstream version the branch is built on.

## Flagged concerns

- The "Checks" workflow will run on the delivery pull request and its "GitHub Actions audit" job will very likely fail, as it has on every fork pull request since 2026-11-02. The decisions put it out of scope, and this plan keeps it out. Chosen side: scope stays "CI (fork)" only; the pull request body names the red "Checks" run as a known, pre-existing failure. Whether delivery may finish while "Checks" stays red is Etienne's call; the plan-stage report raises it for him.
- The decisions ask for a local run of the same checks. On macOS it is not possible today: `bin/rails` crashes on boot with a segmentation fault in the `json` 2.21.2 native extension (Ruby 4.0.10, arm64-darwin). Chosen side: keep the decision and run the checks locally in a Linux container (Docker runs on this machine), which matches CI's platform. It covers the SQLite unit tests only; MySQL and the system tests are proven by the branch CI run. The macOS toolchain stays untouched (rule 8).
- Commit `3d42b35ca` also pinned `ci-checks.yml` (four jobs) and `dependabot-sync-saas-lockfile.yml` to `ubuntu-24.04`, for the same reason that no longer holds. Those lines drift from upstream the same way. Chosen side: they stay out of scope per the decisions; a separate chore after this change can remove them.

## Decisions

- This is a chore: make the CI workflow on main green again; slug and branch `fix-red-main` — settled with the coordinator before the plan stage.
- Scope is the "CI (fork)" workflow only; "Build and publish container image to GHCR", Dependabot and other non-CI failures stay out — settled with the coordinator before the plan stage.
- Delivery is autonomous, Codex no: a fresh Claude critic reads the plan — settled with the coordinator before the plan stage.
- Find the cause from the newest failed run on main and from a local run of the same checks; fix the cause, never skip a test, disable a cop or weaken the workflow — settled with the coordinator before the plan stage.
- Adding, removing or major-upgrading a dependency needs Etienne's approval — settled with the coordinator before the plan stage.
- The delivery may reach ready while the zizmor "Checks" job stays red; only "CI (fork)" must be green; the pull request body records "Checks" as a limitation — settled by Etienne through the campaign coordinator during delivery (2026-12-20).
- Bump jwt 3.2.0 → 3.4.0 and crass 1.0.8 → 1.0.10 in both lockfiles in one commit on this branch, exactly as upstream: the delivery evidence gate needs a passing Bundler Audit, and the fork's sync run 50604227819 could not bring upstream's fix in (its push was refused: the token lacks the `workflows` permission). The pull request body records the failed sync as a limitation — settled by Etienne through the campaign coordinator during delivery (2026-12-20).

## Open questions

None.

## Design

### Domain terms

- Runner image: the GitHub-hosted virtual machine image a job runs on, chosen by `runs-on`.
- `ubuntu-latest`: GitHub's label that today resolves to `ubuntu-26.04`.
- Purge step: the first command of "Install system packages", which removes the runner's own MySQL server before `libmysqlclient-dev` is installed.

### Diagrams

```mermaid
flowchart LR
  push[push to main or branch] --> fork[ci-fork.yml: CI fork]
  fork --> test[test.yml: Tests SQLite and MySQL]
  test --> runner{runs-on}
  runner -- "ubuntu-24.04 (today)" --> fail[purge: Unable to locate mysql-server-core]
  runner -- "ubuntu-latest = 26.04 (plan)" --> ok[purge succeeds, tests run]
```

### Signatures

Not affected: the change is one YAML value; no Ruby class or method changes.

Not checked: no Ruby code changes, so `steep check` has nothing to check.

### Complexity

Not affected: no request path or query changes.

### Invariants

- The fork's `test.yml` equals the `test.yml` of the upstream commit the fork is built on. Today nothing enforces it; the daily sync merge keeps it only while the fork adds no line of its own. Checked by `git diff $(git merge-base HEAD upstream/main) HEAD -- .github/workflows/test.yml`.

### Alternatives

1. Chosen: set `runs-on: ubuntu-latest` in `test.yml`, as upstream has it. Upstream proves this exact file green on `ubuntu-26.04` with Ruby 4.0.10 and `ruby/setup-ruby` 1.348.0. The fork's `test.yml` then has no diff from upstream, so the daily merge cannot conflict on it. The reason for the old pin (no Ruby 3.4.8 build for 26.04) no longer holds.
2. Rejected: pin `runs-on: ubuntu-26.04` explicitly. It is deterministic, but it is a fork-only line in a file upstream maintains. When upstream later moves its runner or the purge step, the fork drifts again, which is exactly how this failure began.
3. Rejected: keep `ubuntu-24.04` and change the purge step to the 24.04 package names, or make it tolerate a missing package. That edits a step upstream owns, tests on an image upstream no longer tests on, and tolerating a failed purge weakens the workflow.

No `architect` agent type is available in this session, so the author weighed these three designs alone; the critic reviews them.

## Design decisions

- Restore `ubuntu-latest` (alternative 1), for the reasons above. Not a conflict with `## Decisions`: it fixes the cause and weakens nothing.
- Revert only the `test.yml` hunk of `3d42b35ca`, not the whole commit: the other two files belong to workflows outside "CI (fork)".

## Integration points

- GitHub Actions hosted runners and the `ubuntu-latest` label.
- `ruby/setup-ruby` (pinned SHA, v1.348.0) and its Ruby 4.0.10 build for `ubuntu-26.04`.
- The `mysql:8.4` service container.
- The "Sync fork with upstream" workflow, which merges upstream into `main` daily and dispatches "CI (fork)" after a merge.

## Files that change

- `.github/workflows/test.yml` — `runs-on: ubuntu-24.04` becomes `runs-on: ubuntu-latest`, so the purge step runs on the image it was written for.
- `Gemfile.lock`, `Gemfile.saas.lock` — jwt 3.4.0 and crass 1.0.10, exactly as upstream, so Bundler Audit passes and the next sync merges without conflict.
- Possibly more, only if the local run or the branch CI run reveals a further failure: each such file is named in its own commit, with the cause.

## Order of work

No acceptance criterion needs a test: the change is configuration, and its proof is the CI run.

1. Fetch `origin` and `upstream`, and rebase `fix-red-main` on `origin/main`. Confirm `git diff $(git merge-base HEAD upstream/main) HEAD -- .github/workflows/test.yml` shows only the `runs-on` line.
2. Change `runs-on: ubuntu-24.04` to `runs-on: ubuntu-latest` in `.github/workflows/test.yml`. Run `yamllint -d relaxed .github/workflows/test.yml`. Commit: "Run the test workflow on ubuntu-latest again".
3. Run the same test commands locally in a Linux container on Ruby 4.0.10, with SQLite: `docker run --rm --platform linux/amd64 -v "$PWD":/src:ro ruby:4.0.10 bash -c 'cp -r /src /app && cd /app && apt-get update && apt-get install -y --no-install-recommends default-libmysqlclient-dev libsqlite3-0 libvips ffmpeg && bundle install && RAILS_ENV=test DATABASE_ADAPTER=sqlite bin/rails db:setup test'`. `linux/amd64` matches the lockfile's `x86_64-linux` platform that CI uses. The read-only mount keeps the worktree untouched; `db:setup` runs only on the container's copy. Run it in the background with a 60-minute limit: `linux/amd64` runs under emulation on this arm64 Mac, and a timeout is not a test failure. The local run covers the SQLite unit tests only; MySQL and the system tests (which need Chrome) are proven by the branch CI run. A failure here goes to step 6 before the push.
4. Push the branch to `origin`. The push triggers "CI (fork)" on `fix-red-main`.
5. Watch the run with `gh run watch` and read `gh run view <id> --log-failed` if it fails.
6. If a test or system test fails, locally or on CI: find its cause. A code bug gets a failing regression test first, then the fix, in its own commit. A gem that needs adding, removing or a major upgrade stops the work and goes to Etienne. Never skip a test, disable a cop or weaken the workflow. Push and watch again; repeat until green, at most three attempts per cause (playbook rule 14).
7. Record the green run's id, its `headSha` and both job conclusions as delivery evidence.
8. After Etienne merges, run the post-merge check under `## Proof`. It is not delivery evidence.

## Risks

- The test steps have not run on `main` since 2026-11-06, and `main` was rebased onto new upstream work and force-pushed on 2026-12-16 (Ruby 4.0.10, fork gems `exception_notification` and `exception_notification-campfire-once`). Failures may hide behind the install step. Steps 3 and 6 handle them; each is a separate cause and commit.
- A local run on macOS is blocked: `bin/rails` crashes on boot (`[BUG] Segmentation fault` in `json-2.21.2/lib/json/common.rb:1079`, Ruby 4.0.10, arm64-darwin). The Linux container in step 3 replaces it. If Docker is unavailable, or the container engine cannot run `linux/amd64`, the implement stage stops and asks Etienne; it never repairs the macOS toolchain. A timeout of the emulated run is not a test failure.
- `ubuntu-latest` moves to a newer image some day. Upstream then meets the same break first and fixes the purge step; the daily sync brings the fix in. This is the trade accepted in alternative 1.
- `ubuntu-26.04` might lose `ruby/setup-ruby` support for a future `.ruby-version`. The upstream run shows it works for 4.0.10 today.

## Proof

- The local test run passes → check: the `docker run` command of step 3 exits 0.
- Both test jobs pass on the branch → check: `gh run list --repo eirvandelden/fizzy --workflow ci-fork.yml --branch fix-red-main --limit 1 --json databaseId,status,conclusion,headSha` shows `headSha` equal to `git rev-parse HEAD`, `status` `completed` and `conclusion` `success`; then `gh run view <id> --repo eirvandelden/fizzy --json jobs --jq '.jobs[] | [.name, .conclusion]'` shows `success` for "Test (OSS) / Tests (SQLite)" and "Test (OSS) / Tests (MySQL)".
- The purge step removes the packages without an apt error → check: `gh run view <id> --repo eirvandelden/fizzy --log | grep -c "Removing mysql-server-core"` prints `2`, and `gh run view <id> --repo eirvandelden/fizzy --log | grep -c "Unable to locate"` prints `0`.
- Invariant: the fork's `test.yml` equals the upstream version it is built on → check: `git fetch upstream main && git diff $(git merge-base HEAD upstream/main) HEAD -- .github/workflows/test.yml` prints nothing.
- Post-merge, not delivery evidence: `main` passes → check: after Etienne merges, `gh run list --repo eirvandelden/fizzy --workflow ci-fork.yml --branch main --event push --limit 1 --json conclusion,headSha` shows `headSha` equal to `git rev-parse origin/main` and `conclusion` `success`.

Per changed file, the unit tests expected:
- `.github/workflows/test.yml`: none; configuration has no tests.
- Any code file changed in step 6: a regression test that fails before its fix, named for the behaviour it restores.

Test setup: none for the configuration change. Step 6 fixes use the existing fixtures.

---
Domain skills applied: dependencies (no gem change planned), ops (CI runner), git workflow.

## Critique

### Round 1 (Claude Opus, fresh session)

- The plan dropped the decided local run of the checks and called the branch CI run the chosen side, without Etienne's approval → fixed (the decision stands: Order of work step 3 runs the same test commands in a Linux container on Ruby 4.0.10, with a new acceptance criterion and Proof line; the macOS toolchain stays untouched)
- The invariant check against a moving `upstream/main` gives a false failure when upstream changes `test.yml` first → fixed (the criterion, invariant and Proof line compare against `git merge-base HEAD upstream/main`)
- Proof check 1 can read a stale or unfinished run → fixed (it now requires `headSha` equal to `git rev-parse HEAD`, `status` `completed` and `conclusion` `success`)
- Proof check 2 counted nothing → fixed (`grep -c` must print `2` for "Removing mysql-server-core" and `0` for "Unable to locate")
- The post-merge check on `main` cannot be delivery evidence and could pick up a dispatched run → fixed (marked post-merge and not evidence, filtered to `--event push`, compared to `git rev-parse origin/main`, and "merge commit" removed)
- `main` was rebased and force-pushed on 2026-12-16, not merged, and the sync workflow failed from 2026-12-12 to 2026-12-16 → fixed (Problem, Affected systems, Invariants and Risks state the rebase, the force-push and the sync history)
- "CI (SaaS)" does run on push and is only disabled in the fork, and the upstream green run is that workflow → fixed (Affected systems and Problem say so)
- The `ubuntu-24.04` pins in `ci-checks.yml` and `dependabot-sync-saas-lockfile.yml` drift the same way → fixed (a Flagged concerns line proposes a separate chore; scope is unchanged per the decisions)

### Round 2 (Claude Opus, fresh session)

- The emulated `linux/amd64` run in step 3 can exceed a foreground tool limit, and a failed emulation had no fallback → fixed (step 3 runs in the background with a 60-minute limit and says a timeout is not a test failure; Risks adds the stop-and-ask when the engine cannot run `linux/amd64`)
- The local run covers only SQLite unit tests without saying so, while MySQL was the failing job → fixed (step 3 and Flagged concerns state that MySQL and system tests are proven by the branch CI run)
