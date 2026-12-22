# No-plain-HTTP scenarios

The check that fails a build when Terraform or a workflow lets one service call another over plain `http://`; script `shared/check-no-plain-http-internal.sh`.

## A service pull request runs the check

- Trigger: the caller's CI calls `reusable-ci-docker.yml`; its `no-plain-http` job runs the script on the caller's repository root.
- What runs: the script scans `*.tf`, `*.tfvars` and `.github/workflows/*.yml|yaml`, skipping `node_modules`, `.git`, `.terraform` and `.ci-shared`. It flags an `http://` URL whose host is an internal service name, a raw load balancer name, or an interpolation that resolves to one (the exact patterns are in the script, which also hard-codes the platform's internal domain).
- Observable result: exit 0 and a green job when nothing is flagged or no file matches. Exit 1 prints `file:line` and the line, then a help text.
- Not flagged: `https://`, localhost, container names, a bare port number, and any line carrying `plaintext-ok:` with a reason on the same line. Use the marker only with a reason; it is the single escape hatch.
- Failure behaviour: the job is red and the pull request shows it. Fix the URL to `https://`, or mark the line.

## Self-test of the check

- Trigger: push to `main` or pull request touching the script, `tests/fixtures/**` or its own workflow `check-no-plain-http-internal.yml`; manual dispatch.
- What runs: the script on `tests/fixtures/pass` must exit 0; on `tests/fixtures/fail` it must exit non-zero and name the four planted lines (three in `main.tf`, one in `.github/workflows/deploy.yml`). `tests/run.sh` makes the same two assertions locally.
- Observable result: job `Fixtures` green or red. Not a merge gate (the ruleset requires no status check).
- Trap: scanning this repository's root skips `tests/fixtures`, so the planted URLs do not fail the scan.

## Related

- [CI scenarios](ci-scenarios.md)
- [Testing](../context/08-testing.md)
