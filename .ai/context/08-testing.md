# Testing — github-workflows

What is tested in this repository, how to run it, how to add a fixture, and what is not tested.

## The three runners

All run from any directory, need only `bash`, `git` and standard Unix tools (`tests/run.sh` needs bash 4 or newer: `shared/check-no-plain-http-internal.sh` uses `mapfile`, so it fails with a false red under bash 3.2), and touch no network, token or AWS account. Each prints `✅` and exits 0, or prints `❌ <reason>` and exits 1.

| Runner | Subject | What it asserts |
|--------|---------|-----------------|
| `tests/run.sh` | `shared/check-no-plain-http-internal.sh` | the fixture `tests/fixtures/pass` passes; the fixture `tests/fixtures/fail` fails and the output names each planted line (`main.tf` lines 3, 5, 7 and `.github/workflows/deploy.yml` line 5) |
| `tests/run-resolve-pair-branch.sh` | `shared/resolve-pair-branch.sh` | a branch of the same name is used without a notice; a missing, empty or invalid name falls back to `main` (a missing one with a notice that does not repeat the name); hostile branch names (command separator, command substitution, backticks) come back as plain text and execute nothing. It builds a local bare repository and passes it as `PAIR_REMOTE_URL` |
| `tests/run-terraform-present.sh` | `shared/terraform-present.sh` | a directory with a nested `.tf` is found; one without is not; a missing directory is a "no", not an error; this repository itself holds no service Terraform. The assertion that matters: a repository with no Terraform must not fail |

## Where they run in the CI

`ci.yml` runs the second and third runner as jobs. No CI job runs `tests/run.sh`: `check-no-plain-http-internal.yml` repeats its two assertions inline and does not call the script, so a change to one must be made in the other. Both workflows run on pull requests only for their path filters and are no merge gate ([07-development.md](07-development.md)). The actionlint job is a lint of the workflow files, not a test.

## Fixtures

`tests/fixtures/pass` and `tests/fixtures/fail` each hold a `main.tf` and a `.github/workflows/deploy.yml`, because that is what the plain-HTTP check scans. The check skips its own fixtures when it scans this repository's root, so the planted URLs do not fail a repository-wide scan.

To add a case for the plain-HTTP check:

1. Put the line in the matching fixture file (a line that must be allowed in `pass`, one that must be flagged in `fail`).
2. For a flagged line, add its `file:line` to the expected list in `tests/run.sh` and to the same list in `check-no-plain-http-internal.yml`. Adding lines above existing ones shifts the numbers: keep new planted lines at the end.
3. Run `bash tests/run.sh`.

A new shared script gets its own `tests/run-<name>.sh` in the same style, and a job in `ci.yml`; the tests are the proof of the script, since the script is only exercised by a caller.

## Not tested

- The reusable workflows themselves: their jobs, conditions and shell steps run only in the callers (a pull request of a service, a deployment). No local runner, no mock of AWS or GitHub.
- `shared/.release-it.json`.
- No coverage is measured; there is no coverage target.
- Security and pinning of actions: the baseline holds shellcheck findings only.

Platform test standards: `Platform, chapter 8, development standards, section "Guard tests"`.
