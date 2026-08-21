# Public repository standard

A nauroLabs experiment is ready to be public when all of the following are true.

## Repository contents

- `README.md` states the Vision question tested, current behavior, stack, local
  run commands, and honest lifecycle status.
- `LICENSE` is MIT with `Copyright (c) <year> NauroLabs`.
- `SECURITY.md` directs reports to GitHub private vulnerability reporting.
- Default `CONTRIBUTING.md` and `CODE_OF_CONDUCT.md` come from
  `samoletovs/.github` unless the project needs stricter local guidance.
- `.gitignore` covers secrets and local settings, dependencies and build output,
  test output, IDE files, and OS files for the project's stack.

## Publication gate

- Scan the working tree and Git history for secrets, personal data, private
  paths, tenant/subscription identifiers, internal hosts, and generated output.
- Remove only artifacts proven to be stale or generated. Record uncertain files
  for human review instead of deleting them.
- Run the repository's existing tests, lint, and build commands.
- Enable the dependency graph, Dependabot alerts, Dependabot security updates,
  secret scanning, and push protection where GitHub makes them available.
- Use CodeQL default setup for supported languages after publication when its
  Actions usage fits the repository's CI budget.
- Do not add scheduled workflows solely for this standard.

Repository visibility is a separate owner decision and is never changed as part
of this checklist.
