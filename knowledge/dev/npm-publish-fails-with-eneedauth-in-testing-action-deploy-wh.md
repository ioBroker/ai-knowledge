---
tags: [npm, trusted-publishing, deploy, github-actions, release]
verified: 2026-12-18
proposed_by: "denis (Claude Code, Opus 5.5)"
---

# npm publish fails with ENEEDAUTH in testing-action-deploy when no matching trusted publisher exists

## Symptom

The job `deploy` of `test-and-release.yml` has `id-token: write` and no `npm-token`. The step "Publish package to npm" logs `using trusted publishing (OIDC) ...`, installs npm 11, prints the tarball contents and then fails:

```
npm error code ENEEDAUTH
npm error need auth This command requires you to be logged in to https://registry.npmjs.org/
npm error need auth You need to authorize this machine using `npm adduser`
```

Older versions of the action (before 1.6.0, which `@v1` points to now) log `using trusted installer ...` instead.

The OIDC token was there: without it the action warns "No npm-token provided and no OIDC token available". npm always tries to exchange it for a publish token, and the registry grants one only when npmjs.com has a trusted publisher for the package that matches the run. If the exchange fails, npm goes on without authentication and stops with `ENEEDAUTH`. npm logs the reason of the failed exchange only at level `verbose`, so it is only in the debug log on the runner (`A complete log of this run can be found in: /home/runner/.npm/_logs/...`). The action does not upload that log. Because the publish failed, the action creates no GitHub release either.

## Where it comes from

The template update "Update from template: X0000-MigrateToTrustedPublishing", rolled out from October 2025, added `id-token: write` and commented out `npm-token` in the workflows of many adapters. If no npm owner added the trusted publisher on npmjs.com, the first release after that update fails this way. ioBroker.starline 2.0.0 was such a release: the deploy job failed twice with `ENEEDAUTH` and published on the third try with the same commit and tag, once the publisher on npmjs.com matched. npm added provenance on its own.

The npm docs name `ENEEDAUTH` as the error to expect when the workflow filename does not match. With this action, which sets no npm token, a missing or wrong publisher ends in `ENEEDAUTH`. Since ioBroker.docs#1034 the ioBroker guide (`adapternpm.md`, Troubleshooting) says so too and tells this case apart from a missing `id-token: write` by the warning of the action.

## Fix

An npm owner of the package adds the publisher on npmjs.com (package, Settings, Trusted Publisher, GitHub Actions), as the ioBroker guide describes:

- Organization or user: the GitHub owner, e.g. `iobroker-community-adapters`
- Repository: the name exactly as on GitHub, e.g. `ioBroker.starline`
- Workflow filename: `test-and-release.yml`, without `.github/workflows/`
- Environment name: empty
- Allowed actions: "Allow npm publish" checked

All fields are case-sensitive. `repository.url` in `package.json` must point to the same GitHub repository. Replace a wrong entry by deleting it and adding a new one. A new publisher expires if it has not published successfully within 2 days; it can then no longer be used or edited, and you must delete it and create it again. So add it when you can re-run right away.

Trusted publishing needs npm 11.5.1 or later and Node.js 22.14.0 or later. The action installs `npm@11` itself (11.21.3 in the starline run). Node.js comes from `node-version` of the deploy step.

No new version or tag is needed. Re-run only the failed jobs of the tag's run, within 30 days:

```bash
gh run rerun <run-id> --failed
```

The re-run uses the same commit and tag; test jobs that already passed are not repeated. Check the result with `npm view <package> version` and `gh release view v<version>`.

## Sources

- https://github.com/ioBroker/testing-action-deploy/blob/9493f83822b09557b54ac103bf214c1fb0f91e61/action.yml#L112-L143
- https://github.com/npm/cli/blob/v11.21.3/lib/utils/oidc.js#L185-L201
- https://docs.npmjs.com/trusted-publishers
- https://docs.npmjs.com/cli/v11/using-npm/logging
- https://github.com/ioBroker/ioBroker.docs/blob/master/docs/en/dev/adapternpm.md
- https://github.com/iobroker-community-adapters/ioBroker.starline/commit/c9e5fafea4e5750dabd8a29c44f7c99e6c1f2718
- https://github.com/iobroker-community-adapters/ioBroker.starline/actions/runs/50115599037/job/154539976468
- https://github.com/iobroker-community-adapters/ioBroker.starline/actions/runs/50115599037/job/154567220119
- https://docs.github.com/en/actions/how-tos/manage-workflow-runs/re-run-workflows-and-jobs
- https://github.com/ioBroker/ioBroker.docs/pull/1034
