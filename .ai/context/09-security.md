# Security

This file describes the tokens and secrets model of the workflows, the protection of this repository, and what a workflow must never do.

## Why this repository is sensitive

A merge to `main` is live in every caller at once and some callers deploy to production (see [02-architecture](02-architecture.md)). The workflows run with the callers' cloud roles and secrets.

## Identities and secrets

- **AWS:** `id-token: write` in the calling job, role from the caller's secret `AWS_ROLE_ARN`; Platform, chapter 8, development standards, section "Access rights and dependencies". Which repository or branch may assume the role is set in the role's trust policy, outside this repository.
- **GitHub App:** an organisation App (secrets `APP_ID`, `APP_PRIVATE_KEY`) gives short-lived read tokens for private Terraform modules and private repositories. A second App (`TRIGGER_APP_ID`, `TRIGGER_APP_PRIVATE_KEY`) can only dispatch the API gateway workflow. Tokens are scoped by `repositories:` where the workflow names the target; the Terraform workflows set no filter, so the token covers every repository the App can read.
- **Terraform git rewrite:** the Terraform workflows rewrite git URLs with the App token in the runner's git config for the rest of the job.
- **Package token:** `NODE_AUTH_TOKEN` (the caller's `secrets.GITHUB_TOKEN` with `packages: read`) reaches the Docker build as a BuildKit secret, not as a layer. `NPM_TOKEN` is accepted but release-it runs without npm publishing. Library publishing uses the workflow's own `GITHUB_TOKEN`. Platform, chapter 8, development standards, section "The package token in builds".
- **Docker Hub:** optional login against rate limits; in the CI workflow a failed login does not fail the job.
- **Secrets are never inherited.** A caller passes each by name.
- **Environments:** no workflow here uses one, so this repository adds no approval step before production; Platform, chapter 8, operations standards, section "No approval before production".

## Permissions and actions

- Most workflows declare the least `permissions` they need; `reusable-ci-docker.yml` and the cross-repo check take the caller's on purpose, the trigger workflow declares none, the desktop build declares one job. A called workflow never exceeds the calling job.
- Third-party actions are pinned by tag, not by hash, and the repository allows only selected actions; see [03-tech-stack](03-tech-stack.md).
- The release job pushes a tag with `GITHUB_TOKEN` and no commit; it never pushes to `main`.

## The main ruleset

An organisation ruleset is active on the default branch: a pull request is required with zero approvals, no force push, no deletion, no bypass. It requires no status check and no approval. `ci.yml` runs on pull requests that touch workflows, `shared/`, `tests/` or the baseline, but it is informational: a red or unfinished check does not block the merge. Platform, chapter 8, development standards, section "Branch protection" asks for approval and required checks; this is a deviation on the register.

## A workflow must never

- pass a secret or token to a step that does not need it (Platform, chapter 8, development standards, section "Access rights and dependencies");
- interpolate an input or a branch name into a shell script (move it to `env:`; see [04-principles](04-principles.md));
- use a static cloud key, or take a role ARN as an input;
- add a trigger that runs untrusted pull-request code with the caller's secrets;
- remove or rename an input, secret or output (it breaks every caller at once).
