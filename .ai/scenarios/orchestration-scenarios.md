# Orchestration scenarios

Flows through `reusable-service-deployment.yml`, which chains the other reusable workflows for one service, and the follow-up trigger of the API gateway. Inputs and secrets: see the workflow files.

## Merge deploys a service

- Trigger: the service's `deploy.yml` on push to `main` calls `reusable-service-deployment.yml`; a caller may put its own approval job (an `environment` with required reviewers) in front, which is not part of this repository. Concurrency group per CodeDeploy application and deployment group, no cancellation: one run waits behind the running one and a further run replaces the waiting one.
- What runs, in order, each step needing the previous: `release-ecr` (see [release-ecr-scenarios](release-ecr-scenarios.md)); `deploy-infrastructure` (Terraform, skipped by `skip_terraform`; passes the released version as `image_tag`); `bootstrap-secrets` (`make <secrets_bootstrap_cmd>`, only if set); `seed-database` (one-off task, only if `seed_command` is set); `deploy-staging` (rolling update, only if a staging service name is set and a release exists); `deploy-ecs` (blue/green, only if a release exists).
- Observable result: the new image runs in production after the CodeDeploy shift; the run is green only if every step that was not skipped succeeded.
- Failure behaviour: a failing step stops the rest. Skipped optional steps do not block `deploy-ecs`; a failure does. No release (no releasable commits) means no staging and no production deployment; Terraform, the secrets bootstrap and the seed still run (with the image tag `<branch>-<sha8>`).
- Trap: a re-run after a failure redeploys the already created version; see the re-run scenario in release-ecr.

## Seeding or a one-off command

- A caller can call `reusable-ecs-run-task.yml` directly (a catalogue update job does) or through `seed_command`; see [run-task-scenarios](run-task-scenarios.md).

## Staging before production

- With `staging_ecs_service_name` and `staging_task_family` set, the same image is rolled out to staging first; see [ecs-codedeploy-scenarios](ecs-codedeploy-scenarios.md). A failing staging rollout stops the production deployment.

## API gateway follow-up

- Trigger: a service's `deploy.yml` has a job of its own (after the caller's API-spec upload job) that calls `reusable-trigger-api-gateway-deploy.yml`.
- What runs: access probe for `TRIGGER_APP_ID` and `TRIGGER_APP_PRIVATE_KEY`; an App token limited to the API gateway repository; a `workflow_dispatch` of its `deploy.yml` on `main` with `service_name`.
- Observable result: HTTP 204 and the gateway deploy starting in that repository. The organisation and repository are hard-coded.
- Failure: missing secrets or any answer other than 204 fails the job. The service stays deployed; only the gateway update is missing. Re-run the job.

## Related

- [Architecture](../context/02-architecture.md)
- [Troubleshooting](../context/10-troubleshooting.md)
