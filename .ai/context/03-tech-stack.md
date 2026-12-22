# Tech Stack

This file names the actions, runners and tools the workflows use and how they are pinned; the pinned values stand in the workflow files.

## Actions

- GitHub-owned: `actions/checkout`, `actions/setup-node`, `actions/upload-artifact`, `actions/download-artifact`, `actions/create-github-app-token`.
- Third party: `aws-actions/configure-aws-credentials`, `aws-actions/amazon-ecr-login`, `docker/login-action`, `hashicorp/setup-terraform`, `softprops/action-gh-release`.
- Every action is pinned by a major-version tag (`@v4`). None is pinned by commit hash and none by branch. Platform, chapter 8, operations standards, section "Pins by kind of dependency" asks for the hash; this is a deviation on the register.
- The repository allows only selected actions (a setting, not a file); a new third-party action must be added there first.

## Runners and languages

- Jobs run on `ubuntu-latest`. The desktop binary build runs a matrix of `macos-14`, `ubuntu-latest` and `windows-latest`.
- Node is set with `actions/setup-node`: 20 in the release and desktop jobs, the input `node_version` (default 22) in npm publish.
- Shell scripts are bash; `jq`, `curl`, `git` and the AWS CLI come from the runner image.

## Tools

- `release-it` with `@release-it/conventional-changelog`, configured by `shared/.release-it.json`, installed with `npm install` at run time without a version. Tags have no `v` prefix.
- Terraform through `hashicorp/setup-terraform`; the input `terraform_version` has the same default in three workflows (see [04-principles](04-principles.md)).
- Docker Compose and `make` in the caller's repository run lint, type-check, build and test.
- `actionlint` runs in `ci.yml` from the image `rhysd/actionlint:latest`, a floating tag, which is a deviation on the register. Existing findings are accepted in `.github/actionlint-baseline.txt`; a new finding fails the check.
- `caxa` packs the desktop CLI binaries.
- No Dependabot configuration exists in this repository; a deviation on the register.
