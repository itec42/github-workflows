# CI scenarios

Flows that check code: a service's CI through the reusable Docker workflow, and this repository's own CI on pull requests.

## Service CI through reusable-ci-docker.yml

- Trigger: a caller's own CI workflow (pull request or push in the service repository) calls `reusable-ci-docker.yml`. Inputs and secrets: see the workflow file.
- What runs: two jobs. `no-plain-http` checks out this repository's `main` into `.ci-shared` and runs the plain-HTTP check on the caller's tree (see [no-plain-http-scenarios](no-plain-http-scenarios.md)); it runs for every caller and has no switch. `test` writes dummy secret files (`database_password.txt`, `api_key.txt`, `jwt_secret.txt`), builds the service image with docker compose, then runs `make lint`, `make type-check`, `make build`, `make <test_target>` and, if `integration_test_target` is set, `make <integration_test_target>`.
- Observable result: two checks in the caller's pull request, green or red. Nothing is published.
- Failure: the first failing `make` target stops the job. A failing Docker Hub login does not (it is `continue-on-error`). Private packages need the caller to pass `NODE_AUTH_TOKEN` and grant `packages: read`; without them the image build fails at the package install.
- Trap: the shell script of the HTTP check always comes from this repository's `main`, whatever ref the caller used for the workflow.

## Pull request that changes this repository

- Trigger: a pull request touching `.github/workflows/**`, `.github/actionlint-baseline.txt`, `shared/**` or `tests/**`; also manual dispatch. A pull request that only touches docs or examples starts nothing.
- What runs (`ci.yml`): `actionlint` over all workflows, compared with the baseline file; `tests/run-terraform-present.sh`; `tests/run-resolve-pair-branch.sh`.
- Observable result: a new actionlint finding (a line not in the baseline) fails the job; a finding that disappeared passes with a notice to commit the regenerated baseline. Swapping one finding for another of the same rule in the same file passes.
- Failure behaviour: the result is informational. The active ruleset requires a pull request but no status check, so a red or unfinished CI does not stop the merge. A merge is live in every caller at once; see [07-development](../context/07-development.md) and [08-testing](../context/08-testing.md).
- The actionlint image is pulled with the floating tag `latest`, so a new actionlint release can turn the job red without any change here.

## Pull request that changes the HTTP check

- Trigger: push to `main` or pull request touching `shared/check-no-plain-http-internal.sh`, `tests/fixtures/**` or `check-no-plain-http-internal.yml`; also manual dispatch.
- What runs: the fixture job; see [no-plain-http-scenarios](no-plain-http-scenarios.md).

## Related

- [Troubleshooting](../context/10-troubleshooting.md)
- [Adding a workflow](../workflows/add-workflow.md)
