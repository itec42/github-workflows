# Architecture

This file explains how a service repository uses a reusable workflow from this repository, which workflows exist, and the patterns they share.

## How a caller uses a workflow

- A reusable workflow declares `on: workflow_call`. The caller starts it from a job with `uses: itec42/github-workflows/.github/workflows/<file>@<ref>` and passes `with:` (inputs) and `secrets:` (by name; `secrets: inherit` is not used).
- The trigger belongs to the caller (`push`, `pull_request`, `schedule`, `workflow_dispatch`). A called workflow cannot be more privileged than its calling job: the caller sets `permissions`.
- Every caller uses `@main`. No tag and no release exists, although README and the examples tell callers to pin `@v2.0.0` and name the owner `ivodenwag`; those refs do not resolve (no tag, other owner). This is a deviation on the register.
- A service repository that calls these workflows provides what they run: a Makefile with the targets `lint`, `type-check`, `build` and the test target, the compose files and `terraform/appspec.yaml` (default `appspec_path`; the job fails when it is missing).
- A merge to `main` is therefore live in every caller at once, with no rollout. That is why a change must stay compatible (see [04-principles](04-principles.md)) and why a pull request that touches a workflow needs care (see [09-security](09-security.md)).
- Inputs and secrets: see the workflow file; it is the contract.

## Catalogue

Trigger kind is how callers start the workflow. "Calls" lists sibling workflows it calls by local path.

| Workflow file | Purpose | Trigger kind | Calls |
|---|---|---|---|
| reusable-ci-docker.yml | Lint, type-check, build, test of a service through docker compose and make; plus the plain-HTTP guard | pull_request, push | none |
| reusable-service-deployment.yml | Master orchestration of one service deployment | push to main, dispatch | release-ecr, terraform-deploy, ecs-run-task, ecs-rolling, ecs-codedeploy |
| reusable-release-ecr.yml | Test, release-it tag, build and push image to ECR | push to main, dispatch | none |
| reusable-terraform-deploy.yml | Terraform init, plan, pre-flight, apply | via service-deployment | none |
| reusable-terraform-check.yml | Terraform fmt and validate on a pull request | pull_request | none |
| reusable-ecs-codedeploy.yml | Blue/green deployment through CodeDeploy | via service-deployment | none |
| reusable-ecs-rolling.yml | Rolling update of one ECS service (staging) | via service-deployment | none |
| reusable-ecs-run-task.yml | One-off Fargate task with a command override (seed) | via service-deployment, dispatch | none |
| reusable-deployment-drift-check.yml | Compare newest release tag with the image running in ECS | schedule | none |
| reusable-trigger-api-gateway-deploy.yml | Dispatch the API gateway deploy workflow in another repository | after a deploy | none |
| reusable-npm-publish.yml | Test, release-it tag, publish a library to GitHub Packages | dispatch | none |
| reusable-cross-repo-contract-check.yml | Run a make target that compares a contract with its copy in another repository | pull_request | none |
| reusable-deploy-ecr.yml | Older stand-alone build, smoke test, push to ECR | no caller known | none |
| reusable-desktop-binary-build.yml | Build and publish the render desktop CLI binaries (product specific) | dispatch (render) | none |
| ci.yml | Own check: actionlint and self-tests, not reusable | pull_request, dispatch | none |
| check-no-plain-http-internal.yml | Own check of the plain-HTTP guard fixtures, not reusable | push, pull_request, dispatch | none |

## Release and deploy chain

A service's deploy workflow calls `reusable-service-deployment.yml` once. It runs release-ecr (test, tag, image), then terraform-deploy (unless skipped), then an optional secrets-bootstrap job (a make target of the caller), the optional seed task, the optional staging rolling update, and last the CodeDeploy deployment, which runs only when a release was created. A caller may call `reusable-trigger-api-gateway-deploy.yml` in a further job. Libraries use `reusable-npm-publish.yml` instead; a repository that only needs an image can call `reusable-release-ecr.yml` directly.

## Patterns every workflow follows

- **Permissions:** declared, least needed; AWS workflows need `id-token: write`. `reusable-ci-docker.yml` and the cross-repo check declare none on purpose and take the caller's; `reusable-trigger-api-gateway-deploy.yml` declares none, and `reusable-desktop-binary-build.yml` declares only a job-level `contents: write` for its publish job. Callers that pass `secrets.GITHUB_TOKEN` as the package token grant `packages: read`.
- **AWS access:** through `aws-actions/configure-aws-credentials`; the role ARN arrives as the secret `AWS_ROLE_ARN`, never as an input. Platform, chapter 8, development standards, section "Access rights and dependencies".
- **GitHub App token:** workflows that read private repositories (Terraform modules, the Docker build, the other repository of a contract check, the dispatch target) create a short-lived token with `actions/create-github-app-token`. Secrets cannot be tested in `if:`, so a probe step decides and a missing secret either skips or fails with a message.
- **Concurrency:** only `reusable-service-deployment.yml` has a group (per CodeDeploy application and group, no cancel). Concurrency ends with the run, so `reusable-ecs-codedeploy.yml` also waits for an active CodeDeploy deployment. The release job retries when a parallel merge moves `main`.
- **Environments:** no workflow here sets `environment:`; a caller may.
- **Shared code:** scripts in `shared/` and `shared/.release-it.json` are read from `main` of this repository at run time (a second checkout or a raw download), whatever ref the caller used. Only the contract check takes a `script_ref`.
- **Wait then fail:** the CodeDeploy and the rolling ECS workflow wait with `continue-on-error`, verify the outcome, and fail in a last step.

See [06-project-structure](06-project-structure.md) for folders and [03-tech-stack](03-tech-stack.md) for the actions.
