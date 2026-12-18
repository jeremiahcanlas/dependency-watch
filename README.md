# dependency-watch

Shared setup for keeping my npm repos' dependencies current and their pull requests checked:

- **[Dependabot](#dependabot)** opens update PRs and fix PRs for vulnerabilities.
- **[PR checks](#pr-checks)** run lint, type check and build on every pull request, Dependabot's included, review any new dependencies for known vulnerabilities, and block merging while they fail.
- **[Security settings](#security-settings)** catch leaked secrets and security bugs in the code.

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

Copy [`examples/pr-checks.yml`](examples/pr-checks.yml) to `.github/workflows/pr-checks.yml`. It runs two jobs side by side.

**run-scripts** installs with `npm ci`, then runs `npm run lint`, `npm run typecheck` and `npm run build`, stopping at the first one that fails. A new push to a PR cancels the run still checking the old commit. A caller that also runs on pushes to its default branch gets a check for every commit there, since those runs never cancel each other. A repo with different scripts passes its own list:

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

**dependency-review** compares the PR's dependencies with the base branch's and fails if the PR adds or upgrades a package with a known high or critical vulnerability. Only packages that ship with the app count; dev dependencies don't block the PR. Dependabot alerts cover what's already on the default branch, and this keeps new vulnerable packages out. It only runs on pull requests, since a push or manual run has no base branch to compare with. It reads the repo's dependency graph, which turning on Dependabot alerts also turns on; without the graph the job fails with `Forbidden`.

The checks don't block merging until you require them. After they have run once, add a ruleset on the default branch (Settings → Rules → Rulesets) with **Require status checks to pass** and pick **pr-checks / run-scripts** and **pr-checks / dependency-review**. Dependabot's PRs then can't merge while a check fails either.

Changes to the workflow here reach every repo on its next run, because callers point at `@main`. That includes the actions it uses: [`.github/dependabot.yml`](.github/dependabot.yml) opens a PR here each Monday when one has a new version, so the callers need no `github-actions` entry of their own. Merging that PR updates every repo at once.

## Security settings

Turn these on in the repo's security settings too. Both are free for public repos.

- **Secret scanning with push protection** blocks a push that contains a recognized key or token, and raises an alert for any already in the git history.
- **CodeQL default setup** scans the JavaScript and TypeScript for security bugs, such as cross-site scripting, and reports them on the PR. Leave its check out of the ruleset: a scan takes a few minutes, and merges shouldn't wait for it.
