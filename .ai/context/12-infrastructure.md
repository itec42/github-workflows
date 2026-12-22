# Infrastructure: github-workflows

What the repository relies on outside itself (it is public, so fetches of its files need no token): GitHub settings, what callers must provide, AWS, registries. The repository has no infrastructure code of its own.

Rules for workflow files and production: Platform, chapter 8, operations standards, section "Workflow files and the safety of production" and section "No approval before production". Checks: Platform, chapter 8, operations standards, section "Checks on every pull request".

## GitHub settings (read from GitHub with `gh api`, not from files)

| Setting | State | Note |
|---|---|---|
| Ruleset on the default branch | organisation ruleset, active, no bypass actors | Blocks deletion and non-fast-forward; requires a pull request with 0 approvals; no required status check, no tag rule |
| CI as merge gate | no | there is no required status check |
| Actions permissions | allowed actions: selected; SHA pinning not required (the actions are pinned by version tag, a deviation on the register) | Allow-list: GitHub-owned actions plus `aws-actions/*`, `docker/login-action`, `hashicorp/setup-terraform`, `softprops/action-gh-release` (and `webfactory/ssh-agent`, used by no workflow). A new third-party action must be added to the list first |
| Tags and releases | none exist | Callers use `@main`: a deviation on the register. A merge is live in every caller at once |
| Environments, own secrets | none used | No workflow sets `environment:` or reads a secret of this repository; the repository's own secrets are not readable here |

## Provided by the caller

Secrets are never inherited; the caller passes each by name. Per workflow: inputs and secrets: see the workflow file.

| Name | Kind | Used by | Purpose |
|---|---|---|---|
| `AWS_ROLE_ARN` | secret | ECS, ECR, drift, service-deployment, release-ecr, terraform-deploy | The role to assume by OIDC. It is a secret, not an input |
| `APP_ID`, `APP_PRIVATE_KEY` | secret | terraform-deploy, terraform-check, cross-repo-contract-check, release-ecr (optional), service-deployment (passes them on) | GitHub App token to read private repositories |
| `TRIGGER_APP_ID`, `TRIGGER_APP_PRIVATE_KEY` | secret | trigger-api-gateway-deploy | A second App that may dispatch a workflow in the API Gateway repository |
| `NODE_AUTH_TOKEN` (the caller's `secrets.GITHUB_TOKEN`) | secret | ci-docker, release-ecr, cross-repo-contract-check, service-deployment (passes it on) | Install of private `@itec42` packages from GitHub Packages |
| `NPM_TOKEN` | secret, optional | release-ecr, service-deployment | Declared, but release-it runs without npm (`--no-npm`), so it is not used for a release |
| `DOCKER_HUB_USERNAME`, `DOCKER_HUB_TOKEN` | secret, optional | ci-docker, release-ecr, npm-publish, service-deployment (passes them on) | Rate-limit login; its failure does not fail the job |
| `DEPLOY_INTENTIONALLY_PAUSED` | repository variable | read by the callers of the drift check | Passed as the `intentionally_paused` input |
| `id-token: write`, `packages: read` or `write`, `contents: read` | job permissions | see the workflow file | A called workflow can only narrow the caller's permissions, so the caller must grant them |

## AWS (reached with the assumed role)

| Piece | Touched by | Note |
|---|---|---|
| IAM role, OIDC | all deploy workflows | Trust policy is outside this repository, not readable here. Region is an input, default `eu-central-1` |
| ECR | deploy-ecr, release-ecr | Login through the ECR login action; repository name is an input |
| ECS | ecs-rolling, ecs-codedeploy, ecs-run-task, drift check | Cluster, service, task family and container are inputs |
| CodeDeploy | ecs-codedeploy | Application and deployment group are inputs; the AppSpec file is the service's |
| Elastic Load Balancing (read) | terraform-deploy | Check of the target group before an ECS service is replaced |
| Terraform state | terraform-deploy | The backend is configured in the caller's Terraform; no bucket name is hard-coded here |

## Other services

| Service | Used for |
|---|---|
| GitHub Packages npm registry `npm.pkg.github.com` | Install of private packages, publish in npm-publish |
| `itec42/tf-aws-api`, workflow `deploy.yml` on `main` | Target of the dispatch in trigger-api-gateway-deploy (hard-coded) |
| `itec42/github-workflows` on `main` | Fetched at run time by ci-docker and terraform-check (checkout of `shared/`) and by cross-repo-contract-check (the ref is its input `script_ref`, default `main`) and by npm-publish, release-ecr (`shared/.release-it.json` by URL) |
| `rhysd/actionlint:latest` | The repository's CI; not pinned |
| `.github/actionlint-baseline.txt` | Accepted actionlint findings, grouped by file and rule; a new one fails CI |
