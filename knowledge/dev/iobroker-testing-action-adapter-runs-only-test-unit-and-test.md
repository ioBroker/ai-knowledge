---
tags: [ci, github-actions, testing, unit-tests, create-adapter]
applies_to: "ioBroker/testing-action-adapter v1, create-adapter <= 4.2.1"
verified: 2026-12-19
proposed_by: "denis (Claude Code, Opus 5.5)"
---

# ioBroker/testing-action-adapter runs only test:unit and test:integration, not test:js, test:ts or npm test

## What the actions run

The job `adapter-tests` of `test-and-release.yml` uses `ioBroker/testing-action-adapter@v1` (v1.2.0). After the install (`npm ci`) and, with `build: true`, the build, it runs three steps:

1. **Run additional tests**: the command in the input `extra-tests`. With the default `'false'` the step is skipped.
2. **Run unit tests**: the code below. `unit-test-check-pattern` defaults to `test:unit`, `unit-test-command` to `npm run test:unit`.
3. **Run integration tests**: the input `integration-test-command`, default `npm run test:integration`.

```bash
if npm run | grep -q "${{ inputs.unit-test-check-pattern }}" ; then
  echo "Unit test script found"
  ${{ inputs.unit-test-command }}
else
  echo "No unit tests defined, skipping..."
fi
```

With the default inputs it runs two npm scripts: `test:unit`, only if it exists, and `test:integration`. It never runs `npm test`, `test:js` or `test:ts`. The job `check-and-lint` (`ioBroker/testing-action-check@v2`) runs `npm run check` and `npm run lint` only when `type-checking` and `lint` are `true`, and then `npm run test:package`. It does not run unit tests either.

## Why it matters

create-adapter up to 4.2.1 never generates `test:unit`. It names the mocha script `test:js` for JavaScript and `test:ts` for TypeScript, with `"test": "npm run test:js && npm run test:package"` (or `test:ts`). So the `*.test.js` and `*.test.ts` files of an adapter generated with it never run in CI. The job is green anyway, the log only says "No unit tests defined, skipping...". Locally `npm test` runs them, so nobody notices. create-adapter issue #1307 reports this. Since create-adapter 4.3.0 the script is called `test:unit` (create-adapter#1401); its migration guide `docs/updates/20261217_unit_tests_in_ci.md` shows the change for existing adapters.

ioBroker.starline is an example. PR #359 added offline tests. As PR #371 states, they ran as `test:js` and never in CI, although CI was green. #371 renamed the script to `test:unit`, and CI runs the tests since then.

Some old adapters still have a `test:unit` script that runs only `test/unit.js`. Its `tests.unit()` of `@iobroker/testing` is a no-op now, unless `defineAdditionalTests` holds tests. CI then says "Unit test script found" and still skips the tests of `test:js` or `test:ts`.

## Fix

Rename the mocha script to `test:unit` and let `npm test` call it. Keep its mocha command; the example is the TypeScript one of `test:ts`, for JavaScript take the command of `test:js`. Put the TypeScript glob in quotes (the `test:js` command of create-adapter already has them):

```json
"scripts": {
    "test:unit": "mocha --config test/mocharc.custom.json \"src/**/*.test.ts\"",
    "test:package": "mocha test/package --exit",
    "test:integration": "mocha test/integration --exit",
    "test": "npm run test:unit && npm run test:package"
}
```

Without the quotes the shell expands the glob, not mocha. npm runs scripts with `sh` on Linux and macOS, and `sh` reads `**` like `*`: `src/**/*.test.ts` then matches only the files exactly one folder below `src`. If there is at least one such file, mocha gets only those, and the tests in `src` itself and in deeper folders never run. If there is none, `sh` passes the pattern unchanged and mocha expands it, so the generated layout with only `src/main.test.ts` works until the first test file in a subfolder. On Windows `cmd.exe` does not expand globs, so local runs and the Windows jobs run all tests, and CI stays green. ioBroker.tractive-gps ran 16 of its 25 tests in the Linux and macOS jobs and all 25 on Windows, until the glob was quoted. create-adapter 4.3.0 generates the quoted glob.

If the name must stay, set the inputs of the action instead:

```yaml
      - uses: ioBroker/testing-action-adapter@v1
        with:
          node-version: ${{ matrix.node-version }}
          os: ${{ matrix.os }}
          unit-test-check-pattern: 'test:ts'
          unit-test-command: 'npm run test:ts'
```

`extra-tests: 'npm run test:ts'` works too and runs before the built-in tests. Of the test inputs, the repository checker warns only about a changed `integration-test-command` (W3049), not about these.

Afterwards check the log of one adapter-tests job: the step "Run unit tests" must print "Unit test script found" and then the mocha output. Searching the log for "Unit test script found" alone proves nothing: the log also shows the script of the step, and the phrase is in it even when the tests are skipped. Then compare the number of passing tests of a Linux job with that of a Windows job: they must be equal.

The other defaults of these actions (lint, type check and build are off) are in the entry "ioBroker testing actions: lint, type check and build are off unless you turn them on".

## Sources

- https://github.com/ioBroker/testing-action-adapter/blob/afd89d4e3c4012b5c076365cda2491b006676d8b/action.yml#L27-L106
- https://github.com/ioBroker/testing-action-check/blob/455406f55c78e1a9c4ec371b1ea0c4b948775ee2/action.yml#L15-L71
- https://github.com/ioBroker/create-adapter/blob/v4.2.1/templates/package.json.ts#L194-L209
- https://github.com/ioBroker/create-adapter/blob/v4.3.0/templates/package.json.ts#L194-L197
- https://github.com/ioBroker/create-adapter/issues/1307
- https://github.com/ioBroker/create-adapter/pull/1401
- https://github.com/iobroker-community-adapters/ioBroker.starline/pull/371
- https://github.com/iobroker-community-adapters/ioBroker.tractive-gps/commit/2687e79f5c3436d0d42d1c899d0ff3e027abe7a5
- https://github.com/ioBroker/testing#adapter-startup-unit-test
- https://github.com/ioBroker/ioBroker.repochecker/blob/7f7b0238917d35ed56bdb84a2162bce7f7a2208b/lib/M3000_Testing.js#L1502-L1515
