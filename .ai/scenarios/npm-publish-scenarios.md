# npm publish scenarios

Releasing a library to GitHub Packages with `reusable-npm-publish.yml`. Inputs and secrets: see the workflow file; the caller setup is in `examples/npm-publish.md`.

## Merge to main publishes a package

- Trigger: a library's release workflow on push to `main` calls the workflow.
- What runs: `test` (compose build, lint, type-check, build, test); with `dry_run` false the `release` job reports a release whenever `release-it` exits 0 and takes the version from `git describe`, also when there was nothing releasable, so the publish then runs against the previous tag; `release` (release-it with the shared config but `--npm.publish=false`; the tag is pushed with the workflow token); `publish` (checkout of the tag, build with the compose files in `build_compose_files` so the output reaches the runner, check that `dist_entry` exists and is not empty, `npm version <tag>` in the working tree, `npm publish` to the GitHub Packages registry).
- Observable result: a tag, a GitHub release and a package version in the registry; outputs `version` and `has_release`; a summary table.
- Rule: the package version comes from the tag, not from the committed `package.json`, and is verified before publish. A published version cannot be taken back.

## Dry run and pre-release

- `dry_run: true`: release-it only reports the version it would create, `has_release` is false, and `npm publish --dry-run` runs. `pre_release` sets a pre-release identifier and the npm dist-tag.

## Failures

- The build output is missing: the verify step fails and names `build_compose_files` (an override must mount the workspace).
- Tag and manifest disagree: the job fails before publishing.
- Package access denied in a consuming repository: the package page must grant that repository access; see the example file.
- Two merges at once can race in the release job (no concurrency group, no retry); re-run the later one.

## Related

- [Release and ECR](release-ecr-scenarios.md)
