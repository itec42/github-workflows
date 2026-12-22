# Glossary — github-workflows

Terms as this repository's files use them.

| Term | Definition |
|------|-----------|
| Reusable workflow | A workflow file in `.github/workflows/` named `reusable-*.yml` whose trigger is `workflow_call`; other repositories run it with `uses:` |
| `workflow_call` | The trigger that makes a workflow callable; its `inputs`, `secrets` and `outputs` are the interface |
| Caller | A workflow in another repository (usually a service) that references a reusable workflow here at `@main` |
| Orchestration workflow | `reusable-service-deployment.yml`, the only workflow that calls other reusable workflows, by local path |
| Pair branch | The branch of the other repository with the same name as the pull request's branch; `main` when there is none |
| Cross-repo contract check | `reusable-cross-repo-contract-check.yml`: runs a make target of one repository against the checked-out pair branch of another |
| Drift check | `reusable-deployment-drift-check.yml`: compares the newest version tag on `main` with the image tag running in ECS; a red job is the alarm |
| Plain-HTTP check | `shared/check-no-plain-http-internal.sh`: fails on an `http://` URL to an internal address in Terraform and workflow files |
| `plaintext-ok:` | Marker on a line that excuses a plain-HTTP URL, with the reason on the same line |
| Fixture | A file under `tests/fixtures/` that the plain-HTTP check must accept (`pass`) or flag (`fail`) |
| Baseline | `.github/actionlint-baseline.txt`: the accepted actionlint findings, counted per file and rule; new ones fail the CI job |
| Shared script | A script in `shared/` that a reusable workflow fetches from `main` of this repository and runs |
| `.ci-shared` | Folder into which a reusable workflow checks out this repository to reach `shared/` |
| Self-test | A `tests/run*.sh` script that proves one shared script |
| Merge gate | A status check that must pass before a merge |
| Pin | Referencing a workflow at a tag or commit instead of `@main` |
