# Shared workflows

Public, generic workflows for the WordPress plugins of this organisation. Nothing private belongs here: public repositories call these files, and anyone can read them.

## `wordpress-compat.yml`: WordPress compatibility

A reusable workflow. Each plugin repository calls it from `.github/workflows/compat.yml`, pinned to a commit of this repository:

```yaml
jobs:
  compat:
    uses: hginnerup-wordpress/.github/.github/workflows/wordpress-compat.yml@<commit>
    permissions:
      contents: write   # the readme commit
      issues: write     # the failure issue
      actions: read     # failing job names for the issue
    secrets:
      CI_VENDOR_DEPLOY_KEY: ${{ secrets.CI_VENDOR_DEPLOY_KEY }}
    with:
      slug: my-plugin
      main-file: my-plugin.php
      stacks: '["none","acf-pro","scf"]'
```

What it does:

1. **Plan.** Asks WordPress.org for the newest WordPress and compares its major.minor with `Tested up to` in `readme.txt`. A scheduled run with nothing new ends here. Manual runs need `force` to test anyway. Pushes and pull requests always test; pull requests from forks never run.
2. **Plugin Check** on the `git archive` package (so `export-ignore` applies), with WordPress's own action.
3. **Tests**, one job per stack and PHP version (the plugin's `Requires PHP` and `php-max`), on a fresh WordPress at the newest version:
   - `php -l` on every PHP file;
   - activating the plugin on its own, then `tests/ci/run.sh bare` from the plugin;
   - installing the stack, then `tests/ci/run.sh stack` (fixtures and page checks);
   - no PHP error, warning, notice or deprecation from the plugin's files or its test fixtures in the PHP log. Messages from WordPress or other plugins are listed but don't fail.
4. **Result.**
   - **Pass on a newer WordPress** (scheduled or manual run on the default branch, every stack run, the branch unchanged since the tests): commits `Tested up to: <major.minor>` to `readme.txt` as `github-actions[bot]`.
   - If the plugin is on WordPress.org and nothing but `readme.txt` and `.wordpress-org/` changed since the release in `Stable tag`, a job in the environment `wordpress-org-readme` sends `readme.txt` and the assets to `trunk` and `tags/<Stable tag>/` with 10up's readme/assets action. It checks the same rule again before it sends anything. Otherwise WordPress.org gets the new readme with the next release.
   - **Failure** in a scheduled or manual run: opens an issue titled `WordPress <version> compatibility tests fail`, or updates the open one, listing the failing jobs and steps.

It never changes a version, tags, releases or deploys code.

### Stacks

A stack joins parts with `+`: `none`, `oxygen4`, `oxygen6`, `acf-pro`, `scf` (Secure Custom Fields from WordPress.org), `acf` (the free ACF from WordPress.org).

Licensed parts come from the organisation's private package repository and need the secret `CI_VENDOR_DEPLOY_KEY`. When it isn't available (not set yet, or a fork), the plan skips those stacks with a note, and "Tested up to" is not raised until every stack has run. No test run contacts a licence server.

| Part | Source | Secret |
| --- | --- | --- |
| `oxygen4`, `oxygen6` | `oxygen/oxygen-<version>.zip` in the organisation's private package repository, the version named in `oxygen/latest-4.txt` or `oxygen/latest-6.txt` (kept current there) | `CI_VENDOR_DEPLOY_KEY` (read-only deploy key) |
| `acf-pro` | `acf-pro/advanced-custom-fields-pro-<version>.zip` in the same repository, the version named in `acf-pro/latest.txt` (kept current there) | `CI_VENDOR_DEPLOY_KEY` |

Licensed files stay under `$RUNNER_TEMP`, outside the workspace, only in the test jobs, and are deleted at the end of each job. The workflow uses no cache. The only artifact is Plugin Check's result list, uploaded by WordPress's Plugin Check action from a job that never fetches licensed files.

### The plugin's side

- `tests/ci/run.sh bare|stack`: the plugin's own fixtures and checks. It gets `wp` (WP-CLI for the test site) and `wpci` on `PATH`, plus `WP_DIR`, `STACK`, `SLUG`, `FIXTURES_DIR` (`tests/fixtures`) and `WPCI_TMP`. The admin is logged in.
  - `wpci get <path> <file> [--admin]`: fetches a page; fails unless HTTP 200.
  - `wpci order <file> <text>...`: the visible text has these texts in this order.
  - `wpci absent <file> <text>...`: the visible text has none of them.
  - `wpci html` / `wpci no-html <file> <snippet>...`: the HTML has (or lacks) these snippets.
  - `wpci login`: logs in again.
- `.gitattributes`: `/tests export-ignore`, so tests never reach the plugin package.
- An environment `wordpress-org-readme` limited to the default branch, with no required reviewer, holding `SVN_USERNAME` and `SVN_PASSWORD`.

### Manual runs

`gh workflow run compat.yml -R <owner>/<plugin> -f force=true -f dry-run=true` tests everything and touches nothing. Add `-f pretend-tested-up-to=<older version>` to see the readme commit and the guard without pushing.

### Changing this workflow

Change it by pull request here, then move each plugin's `uses: …@<commit>` to the merged commit by pull request in the plugin's repository.
