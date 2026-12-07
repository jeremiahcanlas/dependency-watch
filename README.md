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

Dependabot doesn't check that its updates work. Any CI the repo already has runs on its PRs, and that is the only check.

## Things to know

- Changes to `.github/workflows/dependency-report.yml` here reach every repo on its next run, because callers point at `@main`.
- GitHub turns off scheduled workflows in a public repo after 60 days with no activity. If a quiet repo stops getting reports, turn the workflow back on from its Actions tab.
- The workflow's script runs in [`actions/github-script`](https://github.com/actions/github-script). It is written inline because a called workflow can't read files from this repo unless it checks the repo out first.
