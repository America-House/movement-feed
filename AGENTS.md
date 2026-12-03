# Agent instructions

## Engineering standards

These keep changes safe without slowing down releases.

- Contributors should open a pull request from a branch rather than pushing directly to `main`. Repo owners (and the automated daily feed refresh) may commit or merge directly.
- Run `npm test` before merging or pushing so `feed.json` validation passes. Check CI with `gh pr checks` on pull requests.
- Add or update tests under `test/` when feed schema or rules change.
- Update the README when setup or behaviour changes.
- Fill in the PR template (`.github/pull_request_template.md`) briefly when opening a PR: what changed and how it was tested.
- Never commit secrets (keys, tokens, `.env`, signing files). If one leaks, revoke it; deleting the commit is not enough.
