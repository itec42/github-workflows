# Drift check scenarios

The watchdog `reusable-deployment-drift-check.yml`: is the newest release on `main` the image that runs in production? Inputs and secrets: see the workflow file.

## Scheduled comparison

- Trigger: a caller's `deployment-drift.yml` on an hourly schedule (and manual dispatch). Schedules run only on the caller's default branch.
- What runs: checkout of `main` with all tags; nearest semver tag reachable from `main` and the age of the tip commit of `main`; if `main` moved less than `grace_minutes` ago the run is not judged; otherwise AWS credentials by OIDC, the image of the service's current task definition, and the tag after its last colon, compared with the newest tag.
- Observable result: green with a log line when equal; a notice when not judged.
- Failure behaviour: a mismatch fails the job with service, released version, running tag, image and age of `main`. The red job is the alarm (who is notified is GitHub's notification setting, not this repository); no chat or ticket integration exists. Look at the caller's last deploy run for the merge that produced the tag.
- The grace period is measured from the last move of `main`, not from the deployment, so every release has time to roll out.

## No release yet

- With no semver tag the job passes with a notice that nothing can be compared.

## Intentionally paused

- Callers pass `intentionally_paused` from a repository variable. When true, the job logs a notice, does no comparison and passes. Unset the variable when the service should follow `main` again; a forgotten pause hides real drift.

## Not covered

- Only the image tag is compared; task health is not checked.

## Related

- [ECS deployment](ecs-codedeploy-scenarios.md), [release and ECR](release-ecr-scenarios.md)
