# Project Overview: github-workflows

The repository github-workflows holds the reusable GitHub Actions workflows and the small shared scripts that the tec42 services use to test, release, deploy and check themselves.

## Purpose

One implementation of the pipeline steps for all services: a service repository calls a workflow of this repository with `uses: itec42/github-workflows/.github/workflows/<file>@<ref>` instead of carrying its own copy.

## Who uses it

- The service and library repositories call the workflows they need (the CI, deployment, Terraform-check and drift-check workflows; the contract check is called by `ai-webstudio42` only; the API gateway trigger by `identity`, `catalog` and `vehicle-manager`; `forge42` calls only the release workflow, `render` also the desktop build, `catalog` also the run-task workflow); which caller uses which workflow is in the callers' own `.github/workflows`.
- The library repositories call the CI workflow and the npm publish workflow.
- `reusable-service-deployment.yml` chains the release, Terraform and ECS workflows; a service normally calls only that one.

## What is in the repository

- `.github/workflows/`: the reusable workflows (`reusable-*.yml`) and the workflows that run on this repository itself (`ci.yml`, `check-no-plain-http-internal.yml`).
- `shared/`: scripts and one release configuration that the workflows read at run time.
- `tests/`: self-tests of the shared scripts and their fixtures.
- `examples/`: caller examples as Markdown.
- `README.md`, `CHANGELOG.md`: the public description and the change list.

The tree and the role of each file: `06-project-structure.md`.

## Key facts

- No tag and no release exists in the repository, although `README.md` and the examples tell callers to pin `@v2.0.0`. Every caller uses `@main`. A deviation on the register.
- A merge to `main` is live in every caller at once; there is no rollout step.
- The active ruleset on `main` requires a pull request and no status check.
- `ci.yml` (actionlint against a baseline, and the self-tests of two shared scripts) runs on pull requests that touch `.github/workflows/`, the baseline, `shared/` or `tests/`. It is not a merge gate. A second workflow runs the fixtures of the plain-HTTP check.
- Callers pass secrets and inputs; which ones: see the workflow file.

## Standards, upkeep and deviations

- The platform standards stand in Platform, chapter 8, platform standards (the index lists the question and the section). This `.ai` points to them and holds only what is particular to github-workflows.
- Where the code works differently from a standard, the deviation is on the register of deviations from the platform standards (`Registers/deviations-from-the-standards.md` in `project-management`, rows of the project `github-workflows`); it is not a rule of this project.
- After significant changes the `.ai` is brought up to date with `pe-update-ai-context` (Platform, chapter 8, development standards, section "Keeping the AI context current").
- The map from the files of this `.ai` to the architecture documentation: `arc42-map.md`.
