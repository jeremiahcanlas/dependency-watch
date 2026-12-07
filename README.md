# dependency-watch

A shared GitHub Actions workflow that checks an npm project every week and reports the results in a single GitHub issue.

Each run:

1. Runs `npm audit --omit=dev`, so only packages that ship with the app are audited.
2. Runs `npm outdated` on all packages, including dev tools.
3. Writes the report to the issue labelled `dependency-report`:
   - vulnerabilities grouped by severity, critical first, with the advisory and any available fix;
   - outdated packages grouped by dependency type.

The issue opens if anything turns up: any vulnerability, or any outdated package. Later runs edit that same issue and add a comment, because a comment sends a notification and an edit doesn't. When a run finds nothing, the issue gets an "all clear" comment and is closed. Every run also puts the report on its run page in the Actions tab.

## Adding a repo

Copy [`examples/caller.yml`](examples/caller.yml) to `.github/workflows/dependency-report.yml` in the repo. It runs on Mondays at 8:00 New York time. To run it right away, open the repo's Actions tab, pick **Dependency report** and click **Run workflow**.

The repo needs:

- a committed `package-lock.json`, because the workflow uses `npm ci`;
- Issues turned on in its settings.

## Automatic update PRs (optional)

The report only tells you what's out of date. To have the easy updates opened as PRs too, also add:

- [`examples/dependabot.yml`](examples/dependabot.yml) as `.github/dependabot.yml`. On Mondays at 9:00, an hour after the report, Dependabot opens one PR with all minor and patch updates. Major upgrades are left out and stay in the report.
- **Dependabot security updates**, turned on under Settings → Code security, so that fixes for known vulnerabilities get PRs as well.

Dependabot doesn't check that its updates work. Any CI the repo already has runs on its PRs, and that is the only check; the [pull request checks](#pull-request-checks-optional) below add one.

## Pull request checks (optional)

A second shared workflow runs a repo's own checks on every pull request, so a broken change, or a Dependabot update that breaks the build, shows a failing check before anything merges.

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

## Things to know

- Changes to either workflow here reach every repo on its next run, because callers point at `@main`.
- GitHub turns off scheduled workflows in a public repo after 60 days with no activity. If a quiet repo stops getting reports, turn the workflow back on from its Actions tab.
- The workflow's script runs in [`actions/github-script`](https://github.com/actions/github-script). It is written inline because a called workflow can't read files from this repo unless it checks the repo out first.
