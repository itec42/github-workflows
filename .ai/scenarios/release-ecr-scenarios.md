# Release and ECR scenarios

Flows that produce a version tag and an image in ECR: `reusable-release-ecr.yml` (used by the orchestration and, directly, by one caller), plus the older `reusable-deploy-ecr.yml` and the product-specific `reusable-desktop-binary-build.yml`. Inputs and secrets: see the workflow files.

## Merge to main creates a release and an image

- Trigger: a caller's workflow on push to `main` (or manual dispatch) calls `reusable-release-ecr.yml`.
- What runs: `test` (the compose build always; lint, type-check, build and test are skipped by `skip_tests`); `release` (release-it with the shared `.release-it.json`, conventional commits decide the bump: `feat:` gives a minor, `fix:` a patch version, a commit such as `chore:` gives no release and so no deployment; the branch must be `main`); `deploy` (AWS by OIDC, ECR login, build, push).
- Observable result: a semver tag without prefix (for example `1.2.3`) and a GitHub release on `main`; an ECR repository (created if missing, scan on push) with the image tagged by that version; outputs `version` and `has_release`.
- No releasable commits since the last tag: `has_release` is false, nothing is tagged, and the image is built under `<branch>-<sha8>` instead.
- If the tag already exists in ECR, build and push are skipped.

## Re-run of a merge that is already released

- Trigger: someone re-runs the workflow for a commit that is contained in a release tag.
- What runs: the release job asks first whether the commit is an ancestor of any semver tag. If so, release-it is not run; that tag is the version, and the deploy job builds or reuses that image.
- Observable result: log line that the commit is already released and the existing version is deployed. A re-run redeploys; it never creates a new version.

## Concurrent merges

- What runs: release-it is retried up to three times; each attempt re-fetches `main`, deletes semver tags not reachable from `origin/main` (local and remote), then tries again.
- Failure behaviour: after the last attempt the job fails with an error naming the cause. That merge is not released and not deployed to ECS (when the workflow is called directly, its deploy job still pushes an image tagged `<branch>-<sha8>`); re-run once `main` is quiet. No chat or issue notification exists; the failed job is the only signal, plus the drift check ([drift-check-scenarios](drift-check-scenarios.md)).

## Branch build, release job skipped

- The `release` job is also skipped for a commit whose message starts with `chore: release` (also on `main`); the `deploy` job (the ECR push) then runs without `has_release` and the image is tagged `<branch>-<sha8>`.

- Trigger: a branch other than `main` (no manual dispatch); no caller starts it this way today. The release job is skipped by its condition; deploy still runs when tests passed.
- Observable result: an image tagged `<branch>-<sha8>`; no tag.
- Failure: failing tests stop everything, because deploy needs a successful `test` job.

## Private repositories in the image build

- With `private_repositories` set and the App secrets passed, the deploy job creates a GitHub App token for those repositories and hands it to the image build as `GH_TOKEN`. Without the App secrets the build runs without it and fails where it needs the private repository.

## Legacy and product-specific flows

- `reusable-deploy-ecr.yml`: stand-alone build, optional smoke test, push of `<ref>-<sha7>` and `latest` using `docker/Dockerfile`. No caller known in the platform repositories uses it.
- `reusable-desktop-binary-build.yml`: builds the desktop command-line binaries of one product on three operating systems and attaches them to the GitHub release named by `version`. Called by one product's desktop release workflow. Fails if any operating system fails (fail-fast).

## Related

- [Orchestration](orchestration-scenarios.md), [npm publish](npm-publish-scenarios.md)
- [Security](../context/09-security.md)
