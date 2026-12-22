# One-off task scenarios

Running a command once in the service's own ECS environment with `reusable-ecs-run-task.yml`. Inputs and secrets: see the workflow file.

## Seeding during a deployment

- Trigger: the orchestration runs it when `seed_command` is set, after Terraform and before the staging and production steps ([orchestration-scenarios](orchestration-scenarios.md)).
- What runs: network settings (subnets, security groups) are read from the running ECS service named by `service_name`; a Fargate task of `task_family` starts without a public IP, with `sh -c "<command>"` as the container command; the job waits until the task stopped and reads the container's exit code.
- Observable result: output `exit_code`; the task log is in the service's log group, not in the workflow run.
- Failure behaviour: exit code other than 0 fails the job (and, in the orchestration, stops the deployment). The job has a 15 minute limit, so a longer task fails the job while the task may keep running.
- Traps: the command is pasted into a JSON override without escaping, so quotes or backslashes in it break the call; the task uses the current task definition revision of the family, not the image just built (it runs before the deployment steps).

## Manual run from a caller

- Trigger: a caller's `workflow_dispatch` workflow calls the reusable workflow directly (the catalogue service does so with a mode chosen by the person who dispatches).
- Result and failure: as above. A mode that writes to production writes to production; the workflow has no dry run of its own.

## Related

- [ECS deployment](ecs-codedeploy-scenarios.md)
