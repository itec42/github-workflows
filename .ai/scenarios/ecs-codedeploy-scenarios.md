# ECS deployment scenarios

Flows that put an image into an ECS service: blue/green with `reusable-ecs-codedeploy.yml` (production) and rolling with `reusable-ecs-rolling.yml` (staging). Both are normally called by the orchestration ([orchestration-scenarios](orchestration-scenarios.md)). Inputs and secrets: see the workflow files.

## Blue/green deployment

- Trigger: `deploy-ecs` of the orchestration, after a release exists.
- What runs: AWS credentials by OIDC; wait until the deployment group has no deployment in progress; read the current task definition; replace the image with `<ecr_repository>:<image_tag>`; register a new revision; load the service's appspec from the caller repository at `appspec_path` (default `terraform/appspec.yaml`; it must contain the placeholder `<TASK_DEFINITION>`, which the workflow replaces by the new revision) and fill in the task definition; create the CodeDeploy deployment with the configured traffic shifting; wait for CodeDeploy's own result; compare the image of the running task definition with the image just built.
- Observable result: outputs `deployment_id` and `task_definition_arn`, a step summary with a console link, and a green job only when CodeDeploy reports success and the running image matches.
- Rules: the waits are bounded (30 minutes each: for a free deployment group, and for the outcome). The verification runs only after a confirmed success.
- Trap: the `container_port` input is accepted but no step uses it.

## Another deployment is in progress

- What happens: the job polls every 20 seconds instead of failing, because a blue/green termination wait can outlive the previous pipeline run (the caller's concurrency group ends with the run, the deployment group stays busy).
- Failure behaviour: after 30 minutes the job fails with an error naming the stuck deployment. A person must look at it in the CodeDeploy console.

## Deployment fails, rolls back or never resolves

- What happens: the wait step does not fail by itself; a final step fails the job when the status is not success. That covers a failed or rolled-back deployment, a failed wait command and the 30-minute ceiling.
- Observable result: red job; the summary states "❌ Failed, or not confirmed within 30 minutes". Everything depending on it is skipped.
- Recovery: read the deployment in the CodeDeploy console (health check, task start, rollback reason), fix, merge again or re-run the deploy workflow.

## Green deployment, old image still running

- What happens: CodeDeploy reports success but the task definition of the service names another image; the verify step fails the job with expected and running image and the service name.

## Missing appspec or task definition

- A missing file at `appspec_path` or a task family that does not exist fails the job before a deployment is created; the summary names which one.

## Rolling update (staging)

- Trigger: `deploy-staging` of the orchestration, when a staging service is configured.
- What runs: register the new task definition, `update-service`, wait until the service is stable (about ten minutes), then confirm the rollout is completed and the new revision runs.
- Observable result: output `task_definition_arn`; failure of the wait or the confirmation fails the job and with it the production step.

## Related

- [Release and ECR](release-ecr-scenarios.md), [drift check](drift-check-scenarios.md)
- [Troubleshooting](../context/10-troubleshooting.md)
