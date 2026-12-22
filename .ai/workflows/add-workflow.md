# Add or change a reusable workflow

The steps and files for adding or changing a reusable workflow in this repository; platform rules are not repeated here.

## Before you start

- A merge is live in every caller at once. For an existing workflow, keep inputs, secrets and outputs compatible: a new input gets a default, a removed or renamed one breaks callers. Look at the callers' `uses:` lines (search the organisation for the file name) before you change an interface.
- Read the closest existing workflow and copy its conventions. Rules for workflow files and production safety: `Platform, chapter 8, operations standards, section "Workflow files and the safety of production"`; for the pipeline: `Platform, chapter 8, operations standards, section "Principles of the pipeline"`.

## Add a workflow

1. Create `.github/workflows/reusable-<scope>-<action>.yml` with `on: workflow_call`, its `inputs`, `secrets` and, if callers need a result, `outputs`. Give every input a `description`; set `permissions` explicitly and as narrow as the jobs allow.
2. A script that is more than a few lines, or that needs a test, goes into `shared/` with a self-test `tests/run-<name>.sh` and a job in `ci.yml` ([../context/08-testing.md](../context/08-testing.md)). The workflow then checks this repository out (see `reusable-terraform-check.yml` for the pattern) and runs the script from there; it is read from `main`.
3. An untrusted value (a branch name, a pull request title, an input) is never expanded inside `run:`; pass it through `env:` and quote it.
4. A workflow that calls another one does it by local path (`./.github/workflows/<file>`), as `reusable-service-deployment.yml` does.
5. Add the workflow to the caller documentation: a section in `README.md` and, when callers need a guide, a file in `examples/`. The `description` of each input and secret in the workflow file is the source of truth; the README summarises it.
6. Add the file to the structure and catalogue in this `.ai`: [../context/06-project-structure.md](../context/06-project-structure.md), [../context/02-architecture.md](../context/02-architecture.md), and a scenario file when the workflow has traps.

## Check it

1. `bash tests/run.sh`, `bash tests/run-resolve-pair-branch.sh`, `bash tests/run-terraform-present.sh`.
2. actionlint against the baseline ([../context/07-development.md](../context/07-development.md)): a new workflow must add no finding; do not enlarge the baseline for new code.
3. Try it in one caller by pointing its `uses:` at your branch, in a pull request of that caller. Nothing else runs the workflow.

## Open the pull request

Open it into `main`; the CI is informational, not a gate. Say in the description which caller you tried it in and what you saw. After the merge the workflow is live at `@main` for any caller that references it.

## Change an existing workflow

Same checks. Also update the workflow's section in `README.md` and its example, and the scenario file that names it. A change to a shared script is tried by its self-test only (the callers read it from `main`).
