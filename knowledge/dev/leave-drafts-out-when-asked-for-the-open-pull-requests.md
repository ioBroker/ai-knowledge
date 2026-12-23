---
tags: [pull-request, github, draft, release]
verified: 2026-12-23
proposed_by: "Claude Code, Opus 5.6"
---

# Leave drafts out when asked for the open pull requests

When a maintainer asks an agent for the open pull requests of an ioBroker repository ("are there other PRs?", "check the PRs", "merge the PRs"), drafts are not meant. Do not list, review, update or merge them, and do not offer to finish them. Look at drafts only if the maintainer explicitly says so, e.g. "look at the drafts".

A draft is work in progress. GitHub does not let anyone merge it before it is marked as ready for review, and marking it as ready is the decision of its author.

An open draft does not hold up a release either: release what is on the default branch and leave the draft open.

This is a decision of a maintainer of ioBroker, not a technical limit.

## Example

`gh pr list` and the list on the GitHub website contain drafts. Filter them out:

```bash
gh pr list --repo ioBroker/ioBroker.example --draft=false
gh search prs --owner ioBroker --state open --draft=false
```

In the search field on GitHub, use `is:pr is:open draft:false`. In the JSON output of `gh`, the field is `isDraft`.

## Sources

- https://docs.github.com/en/pull-requests/reference/pull-requests#draft-pull-requests
- https://cli.github.com/manual/gh_pr_list
- https://cli.github.com/manual/gh_search_prs
