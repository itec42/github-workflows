# Principles

This file holds the rules particular to writing a reusable workflow here; everything the platform already decides is a pointer.

## Platform standards that apply

- Workflow files are valid for GitHub Actions and checked with `actionlint`: Platform, chapter 8, operations standards, section "Workflow files and the safety of production".
- Pins and shared-workflow refs: Platform, chapter 8, operations standards, section "Pins by kind of dependency".
- Terraform in the pipeline: Platform, chapter 8, operations standards, section "Terraform in the pipeline".
- Access rights and the package token: Platform, chapter 8, development standards, sections "Access rights and dependencies" and "The package token in builds".
- Branches and pull requests: Platform, chapter 8, development standards, section "Git, branches and pull requests".

## Rules for a reusable workflow

- **Stay compatible.** A merge is live in every caller at once. Never rename or remove an input, secret or output; a new input is optional and has a default that keeps today's behaviour.
- **Only `workflow_call`.** The trigger is the caller's. A workflow that triggers itself is not a `reusable-*` file.
- **Naming.** The file is `reusable-<topic>.yml`; inputs and secrets are `snake_case` for inputs and `UPPER_CASE` for secrets (the one exception is the contract check's `node_auth_token`). Give every input and secret a description.
- **Defaults.** `aws_region` defaults to `eu-central-1`, `compose_files` to `docker-compose.yml docker-compose.ci.yml`. A default that appears in several workflows (the Terraform version, the compose files, the CodeDeploy deployment config) is changed in all of them in one pull request.
- **Secrets by name.** Pass and declare each secret; no `secrets: inherit`. The AWS role is the secret `AWS_ROLE_ARN`. A secret that is optional in the declaration but needed for the step fails that step with a message instead of silently skipping, unless skipping is the documented behaviour.
- **No input in a script.** Move `${{ inputs.* }}` to the job or step `env:` and use the shell variable. Several older workflows interpolate inputs into `run:`; do not copy them.
- **Calling a sibling.** Use `./.github/workflows/<file>` without a ref, so the called workflow is the same commit as the calling one.
- **Shared logic.** Logic worth testing goes into `shared/` with a self-test in `tests/` and a job in `ci.yml` (its paths already cover `shared/` and `tests/`). Scripts and the release-it config are read from `main` (see [02-architecture](02-architecture.md)), so a change to them is live at once too.
- **Comments and logs.** No planning ids, names or dates in comments or log text (older comments in the files break this; do not copy them); the rule for comments is `Platform, chapter 8, development standards, section "Comments and JSDoc"`.
- **Neutral.** A workflow does not name a product. Existing exceptions: the desktop binary build, the API gateway dispatch target, the `tec42.io` host list of the plain-HTTP guard, the default `render` of the contract check's `other_repo_dir` and a `render-staging` name in the comment of the rolling workflow.
- **Check before merge.** Run the self-tests (see [08-testing](08-testing.md)); a new `actionlint` finding is fixed; it goes into the baseline only when it is deliberate and the pull request says why (the rule is in [07-development](07-development.md)).
