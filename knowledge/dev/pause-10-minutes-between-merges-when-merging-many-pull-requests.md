---
tags: [pull-request, github, github-actions, merge, ci, runner]
verified: 2026-12-28
proposed_by: "Claude Code, Opus 5.6"
---

# Pause 10 minutes between merges when merging many pull requests

When you merge many pull requests in one go, e.g. the same pull request of ioBroker-Bot in dozens of adapter repositories, wait 10 minutes after each merge before you merge the next one. Never merge them in parallel or in a loop without a pause.

The pause applies to the whole organization, not to each repository: all repositories of an organization share the same runners. The 10 minutes are a decision of a maintainer of ioBroker, not a limit of GitHub.

## Why

Every merge is a push to the default branch and starts "Test and Release" there. With three Node.js versions on Linux and Windows this is one lint job and six test jobs per merge, with macOS nine test jobs.

GitHub limits the jobs that run at the same time per organization. On the Free plan, which `iobroker-community-adapters` uses, it is 20 jobs, at most 5 of them on macOS. A few merges at once fill that. Everything else in the organization then waits behind them: the tests of other pull requests, the auto-merge workflows and releases.

This happened on 2026-12-27 and 2026-12-28 in `iobroker-community-adapters`, when an agent merged 67, 61 and 27 pull requests, each batch in less than two minutes:

- After the first batch, the Linux tests of ioBroker.fronius waited 37 to 50 minutes for a runner and then ran for about one minute. The last macOS job started after more than three hours.
- After the third batch, the lint job of ioBroker.fhem, the first job of the run, was still waiting after 35 minutes, although its test matrix no longer contained macOS.

## How

- Tell the maintainer how long it takes before you start: 60 pull requests need about 10 hours.
- Run the loop in the background and write a log, so that you can continue after an interruption.
- Check all pull requests before the loop. `--match-head-commit` refuses the merge if a pull request has changed since the check.

## Example

`checked.txt` contains one pull request per line: repository, number and the commit that was checked.

```bash
while read -r repo number sha; do
    if gh pr merge "$number" --repo "$repo" --merge --match-head-commit "$sha" < /dev/null; then
        echo "merged $repo#$number" >> merge.log
        sleep 600
    else
        echo "failed $repo#$number" >> merge.log
    fi
done < checked.txt
```

## Sources

- https://docs.github.com/en/actions/reference/limits#job-concurrency-limits-for-github-hosted-runners
- https://github.com/iobroker-community-adapters/ioBroker.fronius/actions/runs/52186639641
- https://github.com/iobroker-community-adapters/ioBroker.fhem/actions/runs/52257110001
- https://cli.github.com/manual/gh_pr_merge
