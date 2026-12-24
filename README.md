# OrgCast report

A GitHub Action that shows how your repository's AI-agent pull requests fare: how often and how fast they are merged, who merges them, whether anyone else reviewed them, and how many were reverted, next to your other pull requests and to the [OrgCast Ledger](https://priyanshi507.github.io/orgcast-arena/ledger.html)'s sample of all public GitHub.

It only reads your repository's pull requests with the workflow's own token, and writes the report to the run's summary page. It posts no comments and changes nothing. Besides the GitHub API, it makes one request: a download of the Ledger's public figures from GitHub Pages, which sends nothing about your repository and can be turned off with `compare: false`. Pull request titles and descriptions are read only to spot agent signatures and reverts; none of them is printed.

## Use

Add `.github/workflows/orgcast-report.yml`:

```yaml
name: OrgCast report
on:
  schedule:
    - cron: "0 6 * * 1"   # every Monday
  workflow_dispatch:
permissions:
  pull-requests: read
jobs:
  report:
    runs-on: ubuntu-latest
    steps:
      - uses: Priyanshi507/orgcast-report@v1.0.0
```

Open the run in the Actions tab to read the report.

For the strongest supply-chain safety, pin the release's commit instead of its tag: `uses: Priyanshi507/orgcast-report@c25b66c8dffc69a6325e4e616e61347f0c9a87da # v1.0.0`.

## Inputs

| Input | Default | Meaning |
|---|---|---|
| `days` | 90 | Pull requests opened in this many days |
| `max-review-checks` | 200 | Most merged pull requests checked for reviews, one API request each |
| `output` | none | Path to also write the figures as JSON |
| `repository` | this repository | Another public repository to report on |
| `compare` | true | Download the Ledger's public figures to compare with; `false` makes no request outside the GitHub API |

## What counts as an agent pull request

A branch named the way Claude Code, Codex, Cursor, Copilot or OpenCode name theirs, the Claude Code line in the description, or the Devin or Copilot coding agent as author. Agent work with no signature counts as other. Reverts are found from pull requests titled "Revert ...", so a revert pushed without a pull request is missed. Merge rate is not a quality score.

## Part of OrgCast

The figures for all public GitHub come from the [OrgCast Ledger](https://github.com/Priyanshi507/orgcast-arena), which seals a daily sample of agent pull requests before their outcome is known and scores them at 14 and 30 days.
