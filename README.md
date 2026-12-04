# renovate-config

Central [Renovate](https://docs.renovatebot.com/) configuration preset shared across [@benbalter](https://github.com/benbalter)'s repositories. Change dependency-update policy for every repo in one place, here.

## Usage

Each repo extends this preset via its `renovate.json`:

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": ["github>benbalter/renovate-config"]
}
```

Renovate resolves [`default.json`](default.json) for a `github>benbalter/renovate-config` reference.

## Policy summary

- **Base**: `config:recommended` (sane defaults + monorepo/related grouping) plus semantic
  commits. GitHub Actions stay on version tags (e.g. `@v4`), not pinned to SHA digests.
- **Auto-merge**: every update auto-merges once CI is green (`:automergeAll`), majors included. CI is the gate: a red PR stays open as a real to-do, and a repo that wants review for some updates sets `"automerge": false` in its own `packageRules`.
- **Lock file maintenance**: weekly refresh of lock files (transitive deps), auto-merged. Runs any time on Monday (`America/New_York`) so a daily Mend run is guaranteed to land in the window. Exempt from `minimumReleaseAge`: a lock file refresh has no release timestamp, and Renovate's default `minimumReleaseAgeBehaviour` (`timestamp-required`) would leave its `renovate/stability-days` status pending forever, so it could never auto-merge.
- **npm below 12 for lock files** (`constraints.npm`): temporary. npm 12 refuses to regenerate a lock file when any package in the tree declares `bundleDependencies` (for example `@tailwindcss/oxide-wasm32-wasi`, which Tailwind CSS 4 pulls in), failing with `EALLOWREMOTE` ([npm/cli#9800](https://github.com/npm/cli/issues/9800)). Renovate then opens the PR with an "Artifact update problem" and a stale lock file, so it can never go green. Remove the constraint once that issue is fixed.
- **Vulnerability alerts**: `osvVulnerabilityAlerts` opens fixes for deps with an OSV advisory,
  bypassing the schedule and release-age window.
- **`platformAutomerge: false`**: Renovate merges only after it observes CI is green, so the
  "tests must pass" gate holds regardless of a repo's branch-protection config. Trade-off: merge
  happens on Renovate's next run (minutes), not the instant CI turns green.
- **`minimumReleaseAge: "7 days"`**: quarantine window so freshly-published (potentially
  malicious) releases have time to be yanked before they auto-merge. Bump to `"14 days"` for a
  stricter posture.
- **No schedule for regular updates**: PRs open on any Renovate run. The Mend-hosted app runs
  a repo only every ~4 hours (daily for repos it marks inactive), so a narrow weekly window
  was almost never hit and backlogs sat in "Awaiting Schedule". `minimumReleaseAge` is the
  throttle instead. `prHourlyLimit` is off (runs are hours apart, so it only capped each run);
  `prConcurrentLimit: 15` caps open PRs per repo. PRs are labeled `dependencies`.
- **Grouping**: GitHub Actions non-major updates in one PR, Actions majors in another; `astro` +
  `@astrojs/*` together. The Actions-majors group sets `groupSlug: github-actions-major` because
  the default slug, `major-github-actions-(major)`, has parentheses, and Cloudflare Workers Builds
  fails any branch whose name isn't a valid preview name.
- **`gitIgnoredAuthors`**: commits by `github-actions[bot]` (e.g. a workflow rebuilding `dist/`)
  don't make Renovate treat its branch as edited, so it keeps rebasing it.
- **TypeScript held below 7** (`allowedVersions: "<7"`): typescript-eslint 8 and `astro check`
  don't support TS 7 yet. Drop the rule once they do.
- **Dependency Dashboard** (from `config:recommended`) for at-a-glance visibility per repo.

## Variants

- **`github>benbalter/renovate-config:instant`**: GitHub native auto-merge (`platformAutomerge`). Only for repos with required status checks.
- **`github>benbalter/renovate-config:quiet`**: `automergeType: "branch"`. Auto-mergeable updates merge straight from their branch once CI is green, with no PR and no notification. Updates needing review still get a PR. Not for repos whose branch protection requires PRs.
- **`local>benbalter/renovate-config:private`**: for private repos, where every PR's CI spends paid Actions minutes. `group:allNonMajor` rolls every minor and patch update into one PR, and `schedule` opens it once a week (Monday before 9am). Majors still get their own PRs on the same schedule, but `prConcurrentLimit: 2` keeps at most two Renovate PRs open at once. Without it, every automerge moves the base branch and Renovate rebases each other open automerge branch, rerunning its CI, so a batch of open majors costs roughly N² runs. Security fixes skip both the schedule and the cap. A repo's own `groupName` rules come after the preset, so they still win.

## Security notes

See the [Renovate security docs](https://docs.renovatebot.com/security-and-permissions/). Key points for this setup: dependency-update CI runs on branches in the target repo, so keep those workflows' `GITHUB_TOKEN` permissions minimal and avoid exposing long-lived secrets to them. `postUpgradeTasks` (arbitrary command execution) is intentionally not used and is disabled on the Mend-hosted app.

## Clearing bot notifications

[`clear-renovate-notifications.yml`](.github/workflows/clear-renovate-notifications.yml) runs every 15 minutes and marks as **done** every notification for a PR or issue opened by a dependency or automation bot (Renovate, Dependabot, github-actions, Copilot), whether it's open, merged, or closed. A thread stays in the inbox if a person reviewed it, a person left the latest comment, a person opened it, or the notification is a mention or assignment.

Setup: create a [classic PAT](https://github.com/settings/tokens) with the `notifications` scope (add `repo` so it can read PRs in private repos; fine-grained PATs don't support the notifications API) and save it as the `NOTIFICATION_TOKEN` repo secret. Run the workflow manually with `dry_run` checked to preview what it would clear, or locally:

```sh
GH_TOKEN=$(gh auth token) DRY_RUN=true node .github/scripts/run-local.js
```

The logic lives in [`clear-renovate-notifications.js`](.github/scripts/clear-renovate-notifications.js) (run by `actions/github-script`); tests run in CI with `node --test .github/scripts/*.test.js`.

GitHub disables scheduled workflows after 60 days without repo activity; Renovate's own PRs here should keep it alive, but re-enable it from the Actions tab if it stops.

## Validate changes

```sh
npx --package renovate renovate-config-validator --strict default.json instant.json quiet.json private.json renovate.json
```
