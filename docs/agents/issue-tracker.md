# Issue Tracker: GitHub

Issues for each Sequeless repo live in that repo's **GitHub Issues**.

## Creating issues

Use `gh issue create` to open a new issue from the CLI. Name the repo the issue is about:

```bash
gh issue create --repo sequeless/<repo> --title "..." --body "..."
```

Or open a new issue in the GitHub UI at `https://github.com/sequeless/<repo>/issues/new`.

## Reading issues

Fetch issues via the `gh` CLI or the GitHub UI.

## PRs as a request surface

**Off** (default). PRs are not triaged; issues are. If you want to enable PRs for triage, edit this file and set `allow_prs: true`.
