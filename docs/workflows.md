# Workflows

What runs in GitHub Actions, who publishes each action, and what it
is for. Deployment is not a workflow: GitHub Pages serves `main`
directly (Settings → Pages → Deploy from a branch), so there is no
build or deploy job to keep green.

## test.yml — Test

Runs on every push and pull request to `main`. One job, three steps:

| Step | Action | Vendor | Purpose |
| --- | --- | --- | --- |
| Checkout | `actions/checkout@v7` | GitHub | Fetch the repository at the pushed commit. |
| Set up Node | `actions/setup-node@v7` (Node 24) | GitHub | Provide the Node runtime the test suite needs (built-in `node:test`; there are no dependencies to install). |
| Test | `node --test tests/gmail-xml.test.js` | — | Run the full suite: XML contract, validation, persistence, theme picker, and the CSS/CSP guard tests. |

Typical usage: nothing to run by hand — it is the pre-merge gate.
The same command runs locally; see the README's Local Development
section.

## Dependabot

`.github/dependabot.yml` watches the `github-actions` ecosystem
only (the app has no runtime dependencies), grouped into one
monthly pull request so action bumps arrive as a single reviewable
change instead of a drip of single-action PRs.
