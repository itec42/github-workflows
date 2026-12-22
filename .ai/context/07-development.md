# Development — github-workflows

The edit loop for this repository: the checks that run on a pull request, actionlint and its baseline, how a change is tried before it is merged, and what the repository does today with branches and releases.

## The edit loop
Branch from `main`, edit, run the self-tests ([00-quick-start.md](00-quick-start.md)) and actionlint (below), update `README.md` and the matching `examples/` file when the interface or behaviour changes, open a pull request, read the CI result, merge.

## The CI on a pull request

`.github/workflows/ci.yml` runs on a pull request that changes `.github/workflows/**`, `.github/actionlint-baseline.txt`, `shared/**` or `tests/**` (and on manual dispatch). A pull request that changes only `README.md`, `examples/` or `.ai/` starts no CI. Its jobs: actionlint against the baseline, `tests/run-terraform-present.sh`, `tests/run-resolve-pair-branch.sh`.

`.github/workflows/check-no-plain-http-internal.yml` runs `tests/run.sh`'s two assertions (also on push to `main`) for changes to the check script, its fixtures or that workflow file.

Neither is a merge gate: the active ruleset requires a pull request and no status check, and a check of a path-filtered workflow must not be required (the reason is in the decision record linked from [arc42-map.md](arc42-map.md)). A pull request can be merged red or before the CI has finished. The red result is yours to act on.

## actionlint and its baseline

actionlint runs as the container `rhysd/actionlint:latest` (an unpinned tag), so Docker is needed locally. The baseline is `.github/actionlint-baseline.txt`: the accepted findings, one line per file and rule with a count, without line numbers. The job compares the current findings to it:

- a finding that is not in the baseline, or one more of a known rule in a file, fails the job;
- only removals pass with a notice to commit the regenerated baseline;
- known blind spot: swapping one finding for another of the same rule in the same file passes.

Regenerate the baseline (the command is also printed by the job):

```bash
docker run --rm -v "$PWD":/repo -w /repo rhysd/actionlint:latest -oneline \
  | sed -E 's/^([^:]+):[0-9]+:[0-9]+: (.*)$/\1\t\2/' \
  | sed -E 's/:[0-9]+:[0-9]+:/:/g' | sort | uniq -c | sed -E 's/^ +//' \
  > .github/actionlint-baseline.txt
```

Commit the regenerated file only when the change removes findings, or when a new finding is deliberate and the pull request says why. The baseline holds shellcheck findings only; nothing checks action pinning or workflow security.

## Trying a change before it is merged

The reusable workflows run only in a caller, so a change is tried there: point one caller's `uses:` at your branch (`...@<branch>`) in a pull request of that caller and read its run. Two traps:

- Scripts in `shared/` and `shared/.release-it.json` are always read from `main`, whatever ref the caller names: `reusable-ci-docker.yml`, `reusable-terraform-check.yml` and `reusable-cross-repo-contract-check.yml` (input `script_ref`, default `main`) check out `main` of this repository, and `reusable-release-ecr.yml` and `reusable-npm-publish.yml` download the config from `main`. A change to a shared script is therefore tried by its self-test, not through a branch of the caller.
- Only `reusable-service-deployment.yml` calls other reusable workflows, by local path, so they resolve to the ref the caller used for it.

`shared/resolve-pair-branch.sh` is not a way to test this repository. It belongs to `reusable-cross-repo-contract-check.yml`: it picks the branch of the other repository that a contract check reads, the branch of the same name as the pull request's, otherwise `main`, so a change that spans two repositories is checked against its counterpart. Its inputs are environment variables (see the script header); the branch name is untrusted input and is never put on a command line.

## The check that no service talks plain HTTP

`shared/check-no-plain-http-internal.sh [root]` fails when a `.tf`, `.tfvars` or `.github/workflows/*.yml` file holds an `http://` URL to an internal address (an internal service name, the raw load-balancer name, or an interpolation that resolves to one). A line marked `plaintext-ok: <reason>` is skipped. `reusable-ci-docker.yml` runs it in every caller, with no input to switch it off. When you change the script, run `bash tests/run.sh` and extend the fixtures ([08-testing.md](08-testing.md)). The domain it knows is hard-coded in the script.

## Branches, commits, merging, releases

Branch names, one pull request per branch, merge method and commit messages: `Platform, chapter 8, development standards, section "Git, branches and pull requests"`; on branch protection `Platform, chapter 8, development standards, section "Branch protection"`. Rationale for the ruleset: [arc42-map.md](arc42-map.md).

What the repository does today:

- Nobody pushes to `main`: the ruleset (organisation level, active, empty bypass list) requires a pull request and blocks force push and deletion; it requires no status check and no approval.
- This repository makes no release. No tag and no GitHub Release exist, although `README.md` and `examples/` tell callers to pin `@v2.0.0` and `CHANGELOG.md` lists versions; every caller uses `@main`. A deviation on the register.
