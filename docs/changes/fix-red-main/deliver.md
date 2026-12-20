# Delivery account: fix-red-main

## Behaviour delivered

- `.github/workflows/test.yml` runs on `ubuntu-latest` again, as upstream does (`f0aab8b5c`). The MySQL purge step finds `mysql-server` and `mysql-server-core` on that image, so both "CI (fork)" test jobs run and pass.
- `jwt` 3.2.0 → 3.4.0 and `crass` 1.0.8 → 1.0.10 in `Gemfile.lock` and `Gemfile.saas.lock` (`a5d2a00a0`), the same lines as upstream `890b27030` and `d4bb7a241`. Bundler Audit passes. Etienne approved this through the campaign coordinator.

## Evidence

- "CI (fork)" run 50614671361 on `a5d2a00a0`: conclusion `success`; "Test (OSS) / Tests (SQLite)" `success`; "Test (OSS) / Tests (MySQL)" `success`. Earlier run 50609441391 on `f0aab8b5c` also passed.
- Purge step in run 50614671361: "Removing mysql-server-core" appears 2 times, "Unable to locate" 0 times.
- `git diff $(git merge-base HEAD upstream/main) HEAD -- .github/workflows/test.yml` prints nothing.

## Check results

- Tests: `bin/rails db:setup test` with SQLite, in a `ruby:4.0.10` `linux/amd64` container: 2876 tests, 16096 assertions, 0 failures, 0 errors, 6 skips.
- Lint: `bin/rubocop`, 1063 files, no offenses. `yamllint -d relaxed .github/workflows/test.yml`: line-length warnings only, no errors.
- Audit: `bin/brakeman`, no warnings. `bin/bundler-audit check --update`, no vulnerabilities.

## Review outcome

- Round 1 (Claude reviewer): one Important, fixed by recording Etienne's gem-bump decision in `plan.md`; one Nit (commit `f0aab8b5c` has no body), dismissed because rewording a pushed commit rewrites history and stales the evidence.
- Round 2 (Claude reviewer): no findings. Codex review not enabled for this plan.

## Limitations

- The "Checks" workflow stays red: its "GitHub Actions audit" (zizmor) job has failed on every fork pull request since 2026-11-02. Out of scope by Etienne's decision; only "CI (fork)" must be green.
- The daily "Sync fork with upstream" run 50604227819 failed on 2026-12-20. The merge succeeded, but GitHub refused the push: the sync token lacks the `workflows` permission, and upstream changed `.github/workflows/test.yml`. Not fixed here.
- The local container run covers the SQLite unit tests only. The MySQL tests and the system tests are proven by the branch CI run.
- Post-merge check, not delivery evidence: the "CI (fork)" run on the new `main` head must conclude `success`.
