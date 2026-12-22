# Contract check scenarios

`reusable-cross-repo-contract-check.yml` compares a contract file of the calling repository with its copy in a paired repository by running a Makefile target of the caller. Inputs and secrets: see the workflow file; caller setup in `examples/cross-repo-contract-check.md`.

## Pull request changes a contract file

- Trigger: a caller's pull request workflow calls it (one call per contract). The caller triggers it; it declares no trigger itself.
- What runs: checkout of the caller; a gate decides whether to run; checkout of this repository's `shared` folder at `script_ref` (default `main`); GitHub App token limited to the other repository; `shared/resolve-pair-branch.sh` picks the branch of the other repository (same name as the pull request branch if it exists there, else `main`); checkout of the other repository; `make <make_target> <make_args>` in the caller.
- Observable result: green when the target passes; a summary naming the contract, the other repository, the branch compared and the status.
- Failure behaviour: a failing make target fails the job. The App secrets are declared optional but the job fails without them.

## Nothing relevant changed, or a fork

- With `relevant_paths` set and no listed file changed in the pull request, the compare is skipped with a notice and the job is green. A pull request from a fork skips the cross checkout and is green. Neither proves the contract holds.

## Branch pairing

- A branch name not valid as a ref, or not present in the other repository, falls back to `main` with a notice. Hostile branch names are passed as data and never executed; `tests/run-resolve-pair-branch.sh` covers this.
- Merge order for paired changes: merge the other repository first, or the pull request compares against its `main`.

## Related

- [CI scenarios](ci-scenarios.md), [testing](../context/08-testing.md)
