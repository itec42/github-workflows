# Project Structure: github-workflows

The folders and files of the repository, what each holds and how the workflow files are named.

## Tree

```
.github/
  actionlint-baseline.txt
  workflows/
    reusable-<topic>.yml      called by other repositories
    ci.yml                    runs on pull requests of this repository
    check-no-plain-http-internal.yml
shared/
  .release-it.json
  README.md
  *.sh                        scripts the workflows run
tests/
  run*.sh                     self-tests, one per shared script
  fixtures/{pass,fail}/       Terraform and workflow files for the HTTP check
examples/                     caller examples (Markdown)
README.md
CHANGELOG.md
```

## What each part holds

- `.github/workflows/reusable-*.yml`: workflows with `on: workflow_call` only. The name is `reusable-<topic>.yml` (for example `reusable-ecs-rolling.yml`); the topic says what the workflow does.
- `.github/workflows/ci.yml`: the check of this repository: actionlint against the baseline and the self-tests of `shared/terraform-present.sh` and `shared/resolve-pair-branch.sh`. Triggered by pull requests on listed paths and by hand.
- `.github/workflows/check-no-plain-http-internal.yml`: runs the fixtures of the plain-HTTP check on pushes to `main` and on pull requests on its own paths.
- `.github/actionlint-baseline.txt`: the accepted actionlint findings, one line per file and rule with a count. A new finding fails `ci.yml`; how it compares: see `ci.yml`.
- `shared/`: the scripts and the release configuration. By default workflows fetch them at run time from the `main` branch of this repository, not from the ref the caller pinned (the contract check has an input `script_ref` for its script). `shared/README.md` describes the release configuration.
- `tests/`: `run.sh` tests the plain-HTTP check, `run-terraform-present.sh` and `run-resolve-pair-branch.sh` test the scripts of the same name. They need no network; the bash they need is in [08-testing](08-testing.md).
- `examples/`: how a caller wires a workflow (cross-repo contract check, ECR deploy with release, ECS with CodeDeploy, npm publish).
- `README.md`: the public description of the workflows, for callers.
- `CHANGELOG.md`: the change list in Keep a Changelog form; it is not tied to tags.
