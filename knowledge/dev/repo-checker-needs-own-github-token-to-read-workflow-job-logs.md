---
tags: [repochecker, github, ci, tooling]
applies_to: "@iobroker/repochecker 5.24.5"
verified: 2026-12-31
proposed_by: "Claude Code, Opus 5"
---

# Repo checker needs OWN_GITHUB_TOKEN to read workflow job logs

Run the repository checker without a GitHub token and it reports warnings about a workflow that ran and went green:

- `[W3050] "test-and-release.yml": could not retrieve log for "check-and-lint" job in ...`
- `[W3052] "test-and-release.yml": could not retrieve log for job "adapter-tests ..." in ...`

After a few runs in the same hour the GitHub API answers with HTTP 403. Then this warning can appear too, and the check can end with `E9999 GLOBAL ERROR`:

- `[W3039] Could not retrieve workflow run data for "test-and-release.yml": ...`

The cause is not the adapter. These checks read the workflow runs and download the job logs from the GitHub API to see the output of `npm run test:package` and `npm run test:integration`. There are two different reasons:

- `W3050` and `W3052` come from the missing token itself: GitHub does not let anonymous requests download job logs, not even those of a public repository.
- `W3039` comes from the rate limit. The list of workflow runs of a public repository can be read without a token, but only 60 anonymous requests per hour and IP address are allowed. One check makes many calls, so the limit is reached quickly.

The variable the checker reads from the environment is **`OWN_GITHUB_TOKEN`**, not `GITHUB_TOKEN`. That is easy to get wrong, because `GITHUB_TOKEN` is the name GitHub Actions uses, and because the README documents a different way: `--env <file>`, a file in `.env` format from which only a variable named `GITHUB_TOKEN` is read. Both work, the environment variable needs no file. A read-only token is enough; the checker only reads.

`--local` does not help: it only decides which files are taken from the working copy, the API calls happen either way.

Since 5.24.4 the checker retries the request for the workflow runs on HTTP 502/503/504. A rate limit (HTTP 403/429) is not retried there and still shows up as `W3039`. The download of the job logs is not retried at all.

## Example

    OWN_GITHUB_TOKEN="$(gh auth token)" \
      npx @iobroker/repochecker@latest https://github.com/<owner>/<repo>/ --local

It logs `using authorization defined by OWN_GITHUB_TOKEN for github URLs (...)` when it picked the token up.

## Sources

- https://github.com/ioBroker/ioBroker.repochecker/blob/1c7b2cb31a88abc7f0bd57546388dfb3628b9a1a/lib/common.js#L11
- https://github.com/ioBroker/ioBroker.repochecker/blob/1c7b2cb31a88abc7f0bd57546388dfb3628b9a1a/lib/common.js#L62-L95
- https://github.com/ioBroker/ioBroker.repochecker/blob/1c7b2cb31a88abc7f0bd57546388dfb3628b9a1a/lib/M3000_Testing.js#L822-L840
- https://github.com/ioBroker/ioBroker.repochecker/blob/1c7b2cb31a88abc7f0bd57546388dfb3628b9a1a/lib/M3000_Testing.js#L1003-L1032
- https://github.com/ioBroker/ioBroker.repochecker/blob/1c7b2cb31a88abc7f0bd57546388dfb3628b9a1a/lib/M3000_Testing.js#L1088-L1150
- https://github.com/ioBroker/ioBroker.repochecker/blob/1c7b2cb31a88abc7f0bd57546388dfb3628b9a1a/README.md
- https://docs.github.com/en/rest/using-the-rest-api/rate-limits-for-the-rest-api
