# Rulesets

## `main-protection.json`

The organisation ruleset that stops every direct push to the default branch, **administrators
included** (the bypass list is empty). It is imported in the GitHub UI: *Organisation settings →
Rules → Rulesets → New ruleset → Import a ruleset*. GitHub does not read this file by itself;
a change here is not a change in GitHub until it is imported again (or edited there).

| Rule | Setting | Why |
|---|---|---|
| Pull request | required, **0 approvals** | nobody pushes to `main`; two people and an empty bypass list mean one required approval would block the author's own merge |
| Required checks | `Test & Build / Test & Build`, `Test & Build / No plain HTTP between services` | the checks of the service CI that run on every pull request |
| Force push, deletion | blocked | `main` is never rewritten or removed |
| Bypass | **empty** | the rule binds administrators too |

**Deliberately not in it**
- *Branch must be up to date*: slows every merge.
- Tag rules: the release job deletes orphaned tags (`reusable-release-ecr.yml`); a tag rule would stop that.
- The Terraform Check as a required check: it runs only when `terraform/` changes, so a required
  check would keep every other pull request waiting for ever.

**Why nothing writes to `main` any more:** the release creates a tag and a GitHub Release only (no
release commit, no `CHANGELOG.md`; see `shared/.release-it.json`).

**Roll-out:** `enforcement` is `evaluate` (log what would be blocked, enforce nothing) first, then
`active`. The list `repository_name.include` starts with the pilot `catalog`; more repositories are
added there, in GitHub, once the pilot has shown that merge, release and deploy still work.
