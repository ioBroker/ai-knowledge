---
tags: [sentry, deploy, github-actions, release, ci, temporary]
applies_to: "ioBroker/testing-action-deploy@v1 with sentry: true, since 2026-12-15"
verified: 2026-12-23
proposed_by: "Claude Code, Opus 5.6"
---

# Sentry is unreachable: ignore the failed Sentry step of the deploy job for now

**Temporary entry.** The Sentry server of ioBroker, `sentry.iobroker.net`, has often been unreachable since 2026-12-15. A maintainer decided on 2026-12-23: ignore a failed Sentry step until the server runs reliably again. This entry is deleted then. If `verified` is more than a few weeks old, check the server first (see the end).

## Symptom

The job `deploy` of `test-and-release.yml` is red after a release. The step "Create Sentry release" of `ioBroker/testing-action-deploy` ends after one to three minutes with:

```
error: API request failed

Caused by:
    0: API request failed
    1: [7] Could not connect to server (Failed to connect to sentry.iobroker.net port 443 after 42752 ms: Could not connect to server)
```

Only adapters with `sentry: true` in the deploy step are affected. The server is not down all the time: some releases in the same days passed the step.

## The release is complete anyway

"Create Sentry release" is the last step of the action. The package is on npm and the GitHub release exists before it starts. Only the release entry in Sentry is missing. Check it:

```bash
npm view iobroker.<adapter> version --prefer-online
gh release view v<version> --repo <owner>/<repository>
```

Only if both show the new version, the release is done: report it as successful and mention the Sentry step in one sentence. If one of them is missing, something else failed too.

## What not to do

- Do not re-run the deploy job. It starts again with `npm publish` and now fails there: `You cannot publish over the previously published versions`. This happened with ioBroker.mqtt 9.5.2.
- Do not release another version or move the tag because of it.
- Do not remove working Sentry options from the workflow because of the outage, and do not change the adapter code. A repository without the secret `SENTRY_AUTH_TOKEN` is a different case: there `sentry: true` does not belong in the workflow.

## When this does not apply

Look at the error first. Ignore only a failed connection to `sentry.iobroker.net`. These are real problems and need a fix:

- A step before it failed, e.g. "Publish package to npm" or "Create Github Release".
- `Required input sentry-token not provided or empty`: the secret `SENTRY_AUTH_TOKEN` is missing in the repository.
- Sentry answers, but refuses the request, e.g. because of the token or the project name.

To see whether the server is back, run this. `000` means that there was no connection:

```bash
curl -s -o /dev/null -m 15 -w '%{http_code}\n' https://sentry.iobroker.net/
```

## Sources

- https://github.com/ioBroker/testing-action-deploy/blob/9493f83822b09557b54ac103bf214c1fb0f91e61/action.yml#L112-L187
- https://github.com/ioBroker/ioBroker.iot/actions/runs/51320679411
- https://github.com/ioBroker/ioBroker.mqtt/actions/runs/50353914397
- https://github.com/ioBroker/ioBroker.influxdb/actions/runs/50491539546
- https://github.com/ioBroker/ioBroker.mqtt/actions/runs/49553940848
- https://github.com/ioBroker/ioBroker.discovery/actions/runs/50919530609
