---
tags: [typescript, build, io-package, github-install, gitignore]
verified: 2026-12-17
proposed_by: "Claude Code, Opus 5.5"
---

# Keep build output out of git and set common.nogit, never use a prepare script

The ioBroker maintainers decided in December 2026: an adapter that is built before it runs does not commit what the build produces, and sets `common.nogit: true` in `io-package.json`. Users install it from npm only. The npm package contains the build output through `files` in `package.json`.

Build output means:

- `build/`, compiled from `src/` by TypeScript,
- `admin/assets/`, `admin/index_m.html` and `admin/tab_m.html`, built from `src-admin/` by Vite,
- `widgets/`, built from `src-widgets/` for vis-2.

Without `common.nogit`, an installation from GitHub (admin: "Install from GitHub", command line: `iobroker url`) gets the repository without these files. The adapter does not start, or its settings page is empty. With `common.nogit: true`, admin disables the adapter in its GitHub installation dialog ("This adapter cannot be installed from git as must be built before installation."), and js-controller refuses an installation from GitHub. The repository checker accepts it: E5019 ("found in package.json, but not found as file") and E1024 are not reported when `nogit` is set and `main` is below `build/`.

Committing `build/` instead also passes the checker, but it is no longer the preferred way. Adapters that build nothing need no `nogit` and stay installable from GitHub: JavaScript, or "TypeScript (without build)" with `"main": "src/main.ts"`, in both cases without a React GUI or widgets.

A `prepare` script that runs `npm run build` is not an alternative. The repository checker reports `prepare`, `preprepare`, `postprepare`, `install` and `postinstall` scripts as errors (E0094): they would run the build on the system of every user during the installation. Build with `npm run build` locally, and in CI with `build: true` in `ioBroker/testing-action-adapter` and `ioBroker/testing-action-deploy`.

Since `@iobroker/create-adapter` 4.2.1 the templates do this: `build/` in `.gitignore` for TypeScript and `common.nogit: true` for every adapter with a build step. `ioBroker.example` is generated from create-adapter and follows with its next update. For an adapter created with an older version, follow the migration guide of create-adapter.

## Example

`io-package.json`:

```json
{
    "common": {
        "nogit": true
    }
}
```

`.gitignore`, for TypeScript with a React settings page:

```gitignore
build/
*.tsbuildinfo
admin/assets/
admin/index_m.html
```

Keep `package-lock.json` in git: the CI installs with `npm ci`.

## Sources

- https://github.com/ioBroker/ioBroker.repochecker/blob/7156745b36e014b419978126923d4e1d31cf9a5b/lib/M5000_Code.js#L1419-L1427
- https://github.com/ioBroker/ioBroker.repochecker/blob/7156745b36e014b419978126923d4e1d31cf9a5b/lib/M1000_IOPackageJson.js#L1728-L1744
- https://github.com/ioBroker/ioBroker.repochecker/blob/7156745b36e014b419978126923d4e1d31cf9a5b/lib/M0000_PackageJson.js#L953-L970
- https://github.com/ioBroker/ioBroker.admin/blob/98cb37d92b16151127581a95063e35077631af24/src-admin/src/components/Adapters/GitHubInstallDialog.tsx#L1065-L1082
- https://github.com/ioBroker/ioBroker.js-controller/blob/0b35cf14cba73212f38572971f67ad31a067f482/packages/cli/src/lib/setup/adapterCompatibility.ts#L25-L45
- https://github.com/ioBroker/create-adapter/blob/master/templates/_gitignore.ts
- https://github.com/ioBroker/create-adapter/blob/master/docs/updates/20261217_nogit.md
- https://github.com/ioBroker/testing-action-adapter/blob/v1.2.0/action.yml
