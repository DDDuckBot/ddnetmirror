# Issue tracker: GitHub

Issues and specs for this repo live as GitHub issues in `DaphnisDuck/ddnetmirror`. Use the `gh` CLI, and pass `--repo DaphnisDuck/ddnetmirror` on every `gh issue` / `gh pr` command (and that path in every `gh api` call) so a fork or stray clone never redirects the target.

## Conventions

- **Create an issue**: `gh issue create --repo DaphnisDuck/ddnetmirror --title "..." --body "..."`. Use a heredoc for multi-line bodies.
- **Read an issue**: `gh issue view <number> --repo DaphnisDuck/ddnetmirror --json number,title,body,labels,comments`.
- **List issues**: `gh issue list --repo DaphnisDuck/ddnetmirror --state open --json number,title,body,labels,comments --jq '[.[] | {number, title, body, labels: [.labels[].name], comments: [.comments[].body]}]'` with appropriate `--label` and `--state` filters.
- **Sub-issue of a parent**: `gh issue create --repo DaphnisDuck/ddnetmirror --parent <parent> ...`, or `gh issue edit <parent> --repo DaphnisDuck/ddnetmirror --add-sub-issue <child>` (`gh` 2.94+). Older `gh`: `gh api --method POST repos/DaphnisDuck/ddnetmirror/issues/<parent>/sub_issues -F sub_issue_id=<child-db-id>`. Without sub-issues, put `Part of #<parent>` at the top of the child body.
- **Blocking**: GitHub's native issue dependencies. `gh issue create --repo DaphnisDuck/ddnetmirror --blocked-by <n>,<n> ...` or `gh issue edit <child> --repo DaphnisDuck/ddnetmirror --add-blocked-by <blocker>` (`gh` 2.94+). Older `gh`: `gh api --method POST repos/DaphnisDuck/ddnetmirror/issues/<child>/dependencies/blocked_by -F issue_id=<blocker-db-id>`, where `<blocker-db-id>` is the numeric **database id** (`gh api repos/DaphnisDuck/ddnetmirror/issues/<n> --jq .id`, _not_ the `#number` or `node_id`). Fallback: a `Blocked by: #<n>, #<n>` line at the top of the child body. A ticket is unblocked when every blocker is closed.
- **Count open blockers**: `gh api repos/DaphnisDuck/ddnetmirror/issues/<n> --jq .issue_dependencies_summary.blocked_by` (0 means startable).
- **Comment**: `gh issue comment <number> --repo DaphnisDuck/ddnetmirror --body "..."`
- **Apply / remove labels**: `gh issue edit <number> --repo DaphnisDuck/ddnetmirror --add-label "..."` / `--remove-label "..."`
- **Close**: post the explanation with `gh issue comment`, then `gh issue close <number> --repo DaphnisDuck/ddnetmirror`. On an already-closed issue, `gh issue close --comment` drops the comment and still exits 0.

## Pull requests as a triage surface

**PRs as a request surface: no.** _(Set to `yes` if this repo treats external PRs as feature requests; `/triage` reads this flag.)_

When set to `yes`, PRs run through the same labels and states via the `gh pr` equivalents (`view`, `diff`, `comment`, `edit --add-label`, `close`), each with `--repo DaphnisDuck/ddnetmirror`. GitHub shares one number space across issues and PRs: resolve a bare `#42` with `gh pr view 42 --repo DaphnisDuck/ddnetmirror`, falling back to `gh issue view`.

## When a skill says "publish to the issue tracker"

Create a GitHub issue as in **Create an issue**.

## When a skill says "fetch the relevant ticket"

Read it as in **Read an issue**.

## Wayfinding operations

Used by `/wayfinder`. The **map** is a single issue with **child** issues as tickets.

- **Map**: one issue labelled `wayfinder:map` holding the Notes / Decisions-so-far / Fog body (`gh issue create --repo DaphnisDuck/ddnetmirror --label wayfinder:map`).
- **Child ticket**: a sub-issue of the map (see **Sub-issue of a parent**), labelled `wayfinder:<type>` (`research`/`prototype`/`grilling`/`task`), assigned to the driving dev once claimed.
- **Blocking**: see **Blocking** above.
- **Frontier query**: the map's open children, minus any with an open blocker or an assignee; first in map order wins.
- **Claim**: `gh issue edit <n> --repo DaphnisDuck/ddnetmirror --add-assignee @me`, the session's first write.
- **Resolve**: comment the answer, close the issue, then append a gist + link to the map's Decisions-so-far.
