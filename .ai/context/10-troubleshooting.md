# Troubleshooting: github-workflows

Real failure messages and states of the workflows, the shared scripts and the repository's own CI, with cause and fix. The text is quoted from the code.

Pipeline of a service: [02-architecture.md](02-architecture.md). Changing a check: [07-development.md](07-development.md), [08-testing.md](08-testing.md).

## Deployment and release

| Message or state | Where | Cause | Fix |
|---|---|---|---|
| `Deployment <id> has been in progress for more than <n>s.` | ecs-codedeploy, wait for a free deployment group | Another deployment holds the group longer than the fixed ceiling of the wait loop (the job waits and polls, it does not fail at once) | Stuck deployment: stop it in the CodeDeploy console. Ceiling too low: it is set in the workflow file, not an input |
| `AppSpec not found at: <path>` | ecs-codedeploy | The service repository has no AppSpec at `appspec_path` | Add the file; the service owns it |
| `Deployment <id> did not resolve within 1800s.` | ecs-codedeploy | CodeDeploy gave no end state in 30 minutes; treated as a failure | Read the deployment in the CodeDeploy console |
| `The deployment's outcome could not be confirmed as successful — failing`, then `Deployment failed - check AWS CodeDeploy console for details` | ecs-codedeploy | Failed, rolled back or unresolved deployment; every dependent job (including Lambda deploys) is skipped | CodeDeploy console, deployment of this run |
| `The deployment reported success, but the service is not running the image this run built.` | ecs-codedeploy | Green deployment, but the running image differs from the expected one | Compare the printed expected and running image; find the run that built the running one |
| `The input for <NAME> is empty (cluster_name, service_name, task_family, container_name, ecr_repository, image_tag must all be set).` | ecs-rolling | A caller left a required value empty (for example staging values unset) | Set the input in the caller |
| `<service> did not become stable: the wait ran out (about 10 minutes) or the call failed.` | ecs-rolling | Service not stable in about 10 minutes, or the AWS call failed (permission, wrong name, throttling); the AWS CLI message follows | Read the message printed below it; check the ECS service events |
| `<service> is stable but did not take the new task definition (rollout state <state>).` | ecs-rolling | Stable, but the PRIMARY deployment is not the new task definition | ECS console, service deployments |
| `Task failed with exit code <n>` | ecs-run-task | The container of the one-off task exited non-zero | The log of the task |
| `release-it could not push after <n> attempts` ... `This merge was NOT released or deployed.` | release-ecr | `main` moved under release-it (concurrent merges) on every attempt | Re-run the workflow once `main` is quiet, or push a new commit. A single `release-it failed on attempt <n>` warning is a retry, not an error |
| `main released <x>, but <y> is running.` | deployment-drift-check (scheduled in the caller) | A merged change is not running (likely causes: the pipeline failed after tagging, or a deployment was skipped) | Find the deploy run of the merge that produced `<x>`. A deliberate stop: the caller passes the `intentionally_paused` input (see the workflow file) |
| `Failed to trigger tf-aws-api deploy (HTTP <code>)` | trigger-api-gateway-deploy | The dispatch did not answer 204 (likely causes: App not installed on that repository, missing Actions write permission, or the workflow missing there) | Check the App installation and permissions |
| `The GitHub App secrets (TRIGGER_APP_ID, TRIGGER_APP_PRIVATE_KEY) were not passed` | trigger-api-gateway-deploy | Secrets not handed to the call | Pass them by name in the caller |

## Terraform

| Message or state | Where | Cause | Fix |
|---|---|---|---|
| `use_ssh_agent is set but the GitHub App secrets (APP_ID, APP_PRIVATE_KEY) were not passed` | terraform-deploy | Private modules need the App token; secrets are not inherited | Pass both secrets by name |
| `<address> would be destroyed and could NOT be recreated.` then `Refusing to apply.` | terraform-deploy, check of ECS service replacements | The plan replaces an ECS service whose target group has no load balancer attached | Attach a listener to the target group, re-run |
| `target group ARN is not known at plan time, cannot verify` or `could not read <arn>. Treating as unsafe.` | terraform-deploy | Unknown ARN or no permission to read it; both count as unsafe | Verify by hand with the printed `aws elbv2` command, then fix the cause |
| `Found errored.tfstate — attempting state push recovery...` | terraform-deploy, after a failed apply | Apply failed and wrote a local state | The step pushes it; still find why the apply failed |
| `no such directory: <dir>` or `no *.tf under: <dir>` | `shared/terraform-present.sh` | Directory missing or without Terraform; terraform-check logs `No .tf files under '<dir>' — nothing to check.` and skips | Pass the right directory input; none needed if the service has no Terraform |
| `The GitHub App secrets (APP_ID, APP_PRIVATE_KEY) were not provided — formatting was checked, validation was not.` | terraform-check | Notice, not a failure: `init` of private modules was skipped | Pass the secrets to get validation |

## Build, publish and contract checks

| Message or state | Where | Cause | Fix |
|---|---|---|---|
| `<dist_entry> is missing or empty.` | npm-publish | The build ran in the container without a bind mount, so output stayed inside | `build_compose_files` must include an override that mounts the workspace, not the CI compose files |
| `package.json says <a> but the release tag is <b>.` | npm-publish | Manifest and tag disagree; publishing would spend the version permanently | Find why `npm version` did not set the tag |
| `Not authorized to perform sts:AssumeRoleWithWebIdentity` | any AWS workflow | The trust policy of the role (outside this repository) does not admit the caller, the calling job lacks `id-token: write`, or the secret `AWS_ROLE_ARN` is wrong | Check the three in this order |
| `Resource not accessible by integration` | any | A `permissions:` block that is missing or too narrow: a called workflow cannot widen the caller's permissions | Grant the permission in the calling job |
| `invalid mount config for type "bind"` in a make target of the CI | ci-docker, release-ecr | The workflow writes only three dummy secret files; a service that binds another `secrets/*.txt` fails when it is missing | Write the file in the service's own step or compose override |
| 401 (release-ecr) or 403 (cross-repo) on installing a private package in a build | ci-docker, release-ecr, cross-repo | The calling job lacks `packages: read`, or `NODE_AUTH_TOKEN` was not passed (`secrets.GITHUB_TOKEN`) | Give the job `packages: read`, pass the token |
| `The GitHub App secrets (APP_ID, APP_PRIVATE_KEY) were not passed — the other repository cannot be read.` | cross-repo-contract-check | Secrets not handed to the call | Pass them by name |
| `Pull request from a fork — the cross checkout is skipped.` / `No file of this contract changed — nothing to compare.` | cross-repo-contract-check | Notices; the check did not run on purpose | None |
| `Health check failed` | deploy-ecr | The container did not answer 200 on the health path | The container logs printed below it |
| `the check passed on the planted fixture` or `the check missed <file:line>` | check-no-plain-http-internal | The scan no longer finds the planted plain-HTTP lines | Fix the scan; read `tests/run.sh` |
| a plain `http://` line reported by the scan | `shared/check-no-plain-http-internal.sh` | Internal address over HTTP | Use HTTPS, or mark the line `plaintext-ok: <reason>` |

## The repository's own CI

| Message or state | Cause | Fix |
|---|---|---|
| `This change introduces actionlint findings that are not in the baseline.` | A new rule, a new file, or one more finding of a rule in a file | Fix the finding, or regenerate `.github/actionlint-baseline.txt` and say why in the pull request |
| `Only removals — please commit the regenerated baseline.` | Notice; the job is green | Regenerate with the command the job prints |
| `actionlint did not run (exit <n>)` | Image pull or run failed (exit above 1) | Re-run; read `actionlint.err` printed below |
| CI did not start | It runs only when the listed paths change; documentation-only pull requests start nothing | None |
| `❌ the allowed fixture was flagged` or `mapfile: command not found` from `tests/run.sh` on a Mac | bash 3.2 (`/bin/bash`) does not know `mapfile`, which the checked script uses | Run it with bash 4 or newer ([08-testing](08-testing.md)) |
| Red CI, merge button still active | No required status check ([12-infrastructure.md](12-infrastructure.md)) | Do not merge red |
