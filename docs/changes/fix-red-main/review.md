# Review: fix-red-main

## Round 1 — 2026-12-20T10:42:03Z — a5d2a00a0

No REVIEW.md or REVIEW.local.md exists; the reviewer's default passes apply. Base: `origin/main`. No uncommitted changes.

Checked and clean:

- Bugs: `runs-on: ubuntu-latest` matches upstream; the invariant check `git diff $(git merge-base HEAD upstream/main) HEAD -- .github/workflows/test.yml` prints nothing. "CI (fork)" run 50609441391 on `f0aab8b5c` concluded `success`; run 50614671361 on HEAD `a5d2a00a0` is still `in_progress`.
- Security: the jwt 3.4.0 and crass 1.0.10 lockfile lines and checksums equal upstream's (`890b27030`, `d4bb7a241`) in both `Gemfile.lock` and `Gemfile.saas.lock`. Every dependent constraint (`jwt (~> 3.0)`, `jwt (>= 1.4, < 4.0)`, `crass (~> 1.0.2)`) still holds. Both are minor or patch bumps, so no approval is needed under the dependency rule.
- Design: no Ruby code changes; nothing to sign, no Demeter or N+1 surface.
- Compliance: the acceptance criteria are proved by CI runs and the invariant check, as `## Proof` says; no test was added, weakened, skipped or deleted.

- [ ] Important: Commit `a5d2a00a0` bumps jwt and crass to satisfy Bundler Audit, which runs in the "Checks" workflow (`ci-checks.yml`). `plan.md` puts "Checks" out of scope, its `## Files that change` does not name the lockfiles, and no decision records the scope change. Playbook rules 21 and 25 put an orthogonal CI fix in its own worktree and pull request. Either move the commit to its own branch, or amend `plan.md` (In scope, Files that change, Decisions) to record why it belongs here — `Gemfile.lock:264` → fixed (docs: plan for fix-red-main)
- [ ] Nit: Commit `f0aab8b5c` ("Run the test workflow on ubuntu-latest again") has no body. It reverts a deliberate pin from `3d42b35ca`; one line on why (the purge step needs the 26.04 package names, and Ruby 4.0.10 builds exist there) helps whoever reads the history — `.github/workflows/test.yml:19` → dismissed: the commit is pushed and rewording it rewrites history and stales the recorded delivery evidence; the reason for the change is in plan.md, the PR body and the commit 3d42b35ca it reverts

## Round 2 — 2026-12-20T10:43:35Z — eff824156

No REVIEW.md or REVIEW.local.md exists; the reviewer's default passes apply. Base: `origin/main`. No uncommitted changes besides this report. New since round 1: `eff824156` ("docs: plan for fix-red-main"), which adds the lockfiles to In scope and Files that change, and records two decisions by Etienne (red "Checks" allowed at ready; jwt and crass bump on this branch).

Checked and clean:

- Bugs: `runs-on: ubuntu-latest` is unchanged; `git diff $(git merge-base HEAD upstream/main) HEAD -- .github/workflows/test.yml` prints nothing. "CI (fork)" run 50609441391 on `f0aab8b5c` concluded `success`; run 50614671361 on `a5d2a00a0` is still `in_progress`, and `eff824156` (plan text only) has no run until it is pushed.
- Security: `git diff upstream/main HEAD -- Gemfile.lock Gemfile.saas.lock` shows no jwt or crass line, so both lockfiles carry upstream's exact versions and checksums. `bin/bundler-audit` prints "No vulnerabilities found".
- Design: no Ruby code changes; nothing to sign, no Demeter or N+1 surface, no glossary term in play.
- Compliance: the round 1 Important is closed by `eff824156`: In scope, Files that change and Decisions now name the lockfile bump and its reason. The acceptance criteria are proved by CI runs and the invariant check, as `## Proof` says; no test was added, weakened, skipped or deleted.

Not raised: two lines in `plan.md` predate the new decisions — `plan.md:59` still calls the red "Checks" run Etienne's open call, and `plan.md:171` says "no gem change planned". `deliver` removes `plan.md` before the pull request, and `## Decisions` states the current position, so neither line can mislead anyone after delivery.
