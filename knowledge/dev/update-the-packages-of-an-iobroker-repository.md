---
tags: [dependencies, update-packages, npm, typescript, github-actions]
verified: 2026-12-31
proposed_by: "Claude Code, Opus 5.5"
---

# Update packages of an ioBroker repository: Node.js 22.22.2 or newer, TypeScript 6, GitHub Actions too

"Update the packages according to ai-knowledge" (German: "Update Pakete nach ai-knowledge") means: raise all packages as far as
the rules below allow, in the root and in every other directory with its own `package.json` (`src-admin`, `src-editor`,
`src-widgets`, `packages/*` and so on), and raise the GitHub Actions in `.github`.

## Rules

These versions are a decision of the ioBroker maintainers, as of 2026-12-21 (Node.js: 2026-12-31):

| What | Version |
|---|---|
| Base version of Node.js | 22.22.2, the minimum of js-controller 8. If `engines.node` of the `package.json` asks for a newer version: that one |
| Packages | the newest release that runs on the base version, new major versions included |
| `typescript` | stays on 6.x (`~6.0.3`), not 7 |
| `@types/node`, `@tsconfig/node<major>` | the major version of the base: `^22` for every `>=22.x` |
| GitHub Actions | the newest major version |

- If `engines.node` allows an older Node.js, e.g. `>=22` or `>=22.19.0`, raise it to `>=22.22.2`. Otherwise packages like
  `@iobroker/types` 8, which requires `>=22.22.2`, would stay back.
- Do not raise `engines.node` further only to get a newer package.
- `src-*` directories usually have no `engines`, so 22.22.2 applies there. Their packages are only needed to build the GUI.
- TypeScript: `typescript-eslint` 8.77.0 allows only `>=4.8.4 <6.1.0`. Check that range before you take a 6.1.
- `@types/node`: a newer major version offers functions that the base version does not have. The repository checker reports it
  (W0066), and the Dependabot configuration of create-adapter blocks it.

The script `update-packages` in many ioBroker repositories does not know these rules. It runs plain `npm-check-updates`, which
would raise `typescript` to 7 and `@types/node` to 26 (tested with ioBroker.javascript on 2026-12-21).

## Packages

List the directories, and leave out templates and test data:

```bash
git ls-files | grep -E '(^|/)package\.json$'
```

Run this in each of them:

```bash
# only if this package.json has no "engines": npm-check-updates needs the base version there
npm pkg set 'engines.node=>=22.22.2'

npx -y npm-check-updates --enginesNode --reject typescript,@types/node -u
npx -y npm-check-updates --filter typescript,@types/node --target minor -u

# only if you have set it above
npm pkg delete engines
```

Without `engines`, `--enginesNode` filters nothing (tested with npm-check-updates 23.1.1). `--target minor` stays within the major version, so correct `typescript` and
`@types/node` by hand if they are on a wrong one.

Then update the lock file in each directory, with the base version of Node.js:

```bash
npm install --engine-strict
```

This also finds indirect dependencies that need a newer Node.js. A newer local Node.js hides them, and `-f` switches the check
off. Use `-f` only where the script `npm` in the root `package.json` already does.

## GitHub Actions

```bash
grep -rhoE "uses: *['\"]?[^ '\"#]+" .github | sort -u
git ls-remote --tags --refs --sort=-v:refname https://github.com/actions/checkout "v*" | head -3
```

- Keep the form: `@v6` becomes `@v7`, a full version stays a full version, a commit hash becomes the hash of the new version.
- Do not rely on "latest release": on 2026-12-21 it was `codeql-bundle-v2.27.7` for `github/codeql-action`, while the action was
  at `v4`.
- Read the release notes of every major version you skip. `actions/setup-node` v5, for example, changed the caching.

## Check

1. Read the release notes of packages with a new major version and adapt the code. If a package cannot be updated, keep the last
   version that works.
2. Run lint, type check, build and tests in every directory that has these scripts.
3. Report which packages stayed back and why.

## Sources

- https://github.com/ioBroker/ioBroker.js-controller/blob/v8.0.5/packages/controller/package.json
- https://github.com/raineorshine/npm-check-updates/blob/v23.1.1/README.md#L276-L412
- https://github.com/typescript-eslint/typescript-eslint/blob/v8.77.0/packages/typescript-eslint/package.json#L60-L63
- https://github.com/ioBroker/ioBroker.example/blob/master/TypeScriptReact/src-admin/package.json
- https://github.com/ioBroker/ioBroker.repochecker/blob/7156745b36e014b419978126923d4e1d31cf9a5b/lib/M0000_PackageJson.js#L1495-L1535
- https://github.com/ioBroker/create-adapter/blob/master/templates/_github/dependabot.yml.ts
- https://github.com/ioBroker/ioBroker.javascript/blob/023090e0b48473b810fba4809834960920ef0c3a/package.json#L104
- https://docs.npmjs.com/cli/v11/using-npm/config#engine-strict
- https://github.com/npm/npm-install-checks/blob/v9.0.0/lib/index.js#L5-L24
- https://github.com/actions/setup-node/releases/tag/v5.0.0
