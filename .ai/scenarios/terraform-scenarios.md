# Terraform scenarios

Flows that check or apply a service's Terraform: `reusable-terraform-check.yml` on pull requests, `reusable-terraform-deploy.yml` in a deployment. Inputs and secrets: see the workflow files.

## Terraform check on a pull request

- Trigger: a caller's `terraform-check.yml` calls `reusable-terraform-check.yml` on a pull request.
- What runs: checkout; checkout of this repository's `main` into `.ci-shared`; `shared/terraform-present.sh` decides whether any `*.tf` exists under `terraform_dir`. If none, the job passes without doing anything. Otherwise `terraform fmt -check -recursive`, then, when the GitHub App secrets are passed, `init -backend=false` and `validate` with the App token rewriting `git@github.com:` module URLs to https.
- Observable result: green when formatting and validation pass. Without the App secrets validation is skipped with a notice, and only the format check counts.
- Failure: unformatted code or an invalid configuration fails the job. No plan is made and no AWS access is used.
- Trap: `terraform_version` must equal the one used by the deploy workflow; the default is duplicated in three workflows.

## Terraform apply inside a deployment

- Trigger: `reusable-service-deployment.yml` calls `reusable-terraform-deploy.yml` after the image release, unless `skip_terraform` is set; see [orchestration-scenarios](orchestration-scenarios.md).
- What runs: checkout; access probe (fails if `use_ssh_agent` is true and the App secrets are missing); App token and git URL rewrite for private modules; AWS credentials by OIDC; `init`, `validate`, `plan -out`; the plan is uploaded as an artifact (kept 30 days) and apply runs only from that saved plan; the pre-flight; `apply`; the media-isolation script if the service has `scripts/verify-media-iam-isolation.sh`; outputs.
- Pre-flight: the plan is read as JSON. If it replaces an ECS service, the target group of that service must have a load balancer attached; otherwise, or when its ARN is not known at plan time or the target group cannot be read, the job refuses to apply (the check looks only at replacements, a delete and a create of the same address). Fix: give the service a keepalive listener on that group, re-run.
- Observable result: output `terraform_outputs` (JSON) and a step summary that prints every Terraform output.
- Failure behaviour: if apply fails, the job pushes the errored state (`terraform state push errored.tfstate`) so the partial result is not lost, then fails; the deployment stops before any ECS step. The `image_tag` input becomes `TF_VAR_image_tag`.
- Trap: the App token has no repository filter, so it can read every organisation repository the App is installed on, and stays in the runner's git config for the rest of the job.

## Related

- [Infrastructure](../context/12-infrastructure.md)
- [Security](../context/09-security.md)
- [Troubleshooting](../context/10-troubleshooting.md)
