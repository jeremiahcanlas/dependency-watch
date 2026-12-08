# dependency-watch

Shared setup for keeping my npm repos' dependencies current and their pull requests checked:

- **[Dependabot](#dependabot)** opens update PRs and fix PRs for vulnerabilities.
- **[PR checks](#pr-checks)** run lint, type check and build on every pull request, Dependabot's included, and block merging while they fail.

## Dependabot

Copy [`examples/dependabot.yml`](examples/dependabot.yml) to `.github/dependabot.yml`. Every Monday at 9:00 New York time, Dependabot opens:

- one PR with all minor and patch updates;
- a separate PR for each major update, to test and merge on its own. To skip one, comment `@dependabot ignore this major version` on its PR.

`@types/node` majors are skipped on purpose. The types should match the Node version in `.nvmrc`, so bump them by hand when the repo moves to a new Node. Leave that rule out in a repo that doesn't use `@types/node`.

Then turn these on in the repo's security settings:

- **Dependabot alerts**: one alert per known vulnerability, in the Security tab. An alert closes itself when the fix reaches the default branch.
- **Dependabot security updates**: a fix PR for each alert, opened as soon as the advisory is published, not on the weekly schedule.

Dependabot waits 3 days after a release before proposing it in a version update, so a broken or compromised release has time to be pulled first. Security updates don't wait.

## PR checks

Copy [`examples/pr-checks.yml`](examples/pr-checks.yml) to `.github/workflows/pr-checks.yml`. It installs with `npm ci`, then runs `npm run lint`, `npm run typecheck` and `npm run build`, stopping at the first one that fails. A repo with different scripts passes its own list:

```yaml
jobs:
  pr-checks:
    permissions:
      contents: read
    uses: jeremiahcanlas/dependency-watch/.github/workflows/pr-checks.yml@main
    with:
      scripts: lint test build
```

The repo needs:

- a committed `package-lock.json`;
- an `.nvmrc`, which sets the Node version.

The check doesn't block merging until you require it. After it has run once, add a ruleset on `main` (Settings → Rules → Rulesets) with **Require status checks to pass** and pick **pr-checks / run-scripts**. Dependabot's PRs then can't merge while the check fails either.

Changes to the workflow here reach every repo on its next run, because callers point at `@main`.
