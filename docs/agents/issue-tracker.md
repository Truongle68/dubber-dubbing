# Issue tracker: GitHub

Issues and specs for this repo live in GitHub Issues. Use the `gh` CLI.

## Conventions

- **Create an issue**: `gh issue create --title "..." --body "..."`
- **Read an issue**: `gh issue view <number> --json number,title,body,labels,comments`
- **List issues**: `gh issue list` with appropriate state and label filters.
- **Comment, label, or close**: use `gh issue comment`, `gh issue edit`, and `gh issue close`.
- **Sub-issues**: use GitHub sub-issues when available; otherwise include `Part of #<parent>` in the child issue.
- **Dependencies**: use GitHub's native issue dependencies when available; otherwise include a `Blocked by: #<n>` line.
- **PRs as a request surface: no.** External PRs are not treated as feature requests by default.

Infer the repository from the configured Git remote. Before the first issue-creation action in a session, verify the target with `gh repo view --json nameWithOwner`. Only create issues in the user's repository.

When a skill says to publish to the issue tracker, create a GitHub issue. When it says to fetch a ticket, read the relevant GitHub issue.
