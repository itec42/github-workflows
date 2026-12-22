# Quick start — github-workflows

How to work in this repository: clone, change a workflow, run the self-tests, open a pull request.

## What you need

- `git` and `bash`: the three self-test scripts need nothing else (no Node, no Terraform, no install), but `tests/run.sh` needs bash 4 or newer because the script it tests uses `mapfile` (the macOS `/bin/bash` 3.2 prints a false red; use a newer bash). There is no Makefile.
- Docker, only to run actionlint the way the CI does ([07-development.md](07-development.md)).

## Clone
```bash
git clone git@github.com:itec42/github-workflows.git && cd github-workflows
git switch -c <branch>      # names: see 07-development.md
```

## Run the self-tests
```bash
bash tests/run.sh                        # the plain-HTTP check against its two fixtures
bash tests/run-resolve-pair-branch.sh    # the pair-branch script (uses a local bare repository, no network)
bash tests/run-terraform-present.sh      # the Terraform-present script
```

Each prints `✅` and exits 0, or `❌ <reason>` and exits 1: [08-testing.md](08-testing.md).

## Change a workflow

Edit the file in `.github/workflows/` (a new workflow: [../workflows/add-workflow.md](../workflows/add-workflow.md)), run actionlint against the baseline ([07-development.md](07-development.md)), and update `README.md` and `examples/` in the same pull request.

A merge to `main` is live in every caller at once: the callers reference these workflows at `@main`. Read [04-principles.md](04-principles.md) before changing the inputs or outputs of an existing workflow.

## Open a pull request
Push the branch and open a pull request into `main`; `Platform, chapter 8, development standards, section "Git, branches and pull requests"`. The ruleset on `main` requires a pull request and no status check, so the CI runs (actionlint and two of the three self-test runners; the plain-HTTP self-test runs only inline in its own workflow) on a pull request that touches its listed paths but does not block the merge: read its result before you merge. Details: [07-development.md](07-development.md).

Next: [01-overview.md](01-overview.md).
