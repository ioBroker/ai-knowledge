---
tags: [ci, github-actions, testing, unit-tests, create-adapter]
applies_to: "ioBroker/testing-action-adapter v1, create-adapter <= 4.2.1"
verified: 2026-12-18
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

create-adapter, up to the current 4.2.1, never generates `test:unit`. It names the mocha script `test:js` for JavaScript and `test:ts` for TypeScript, with `"test": "npm run test:js && npm run test:package"` (or `test:ts`). So the `*.test.js` and `*.test.ts` files of a generated adapter never run in CI. The job is green anyway, the log only says "No unit tests defined, skipping...". Locally `npm test` runs them, so nobody notices. create-adapter issue #1307 reports this. create-adapter#1401 renames the script to `test:unit` for the first release after 4.2.1 and adds a migration guide for existing adapters (`docs/updates/20261217_unit_tests_in_ci.md`).

ioBroker.starline is an example. PR #359 added offline tests. As PR #371 states, they ran as `test:js` and never in CI, although CI was green. #371 renamed the script to `test:unit`, and CI runs the tests since then.

Some old adapters still have a `test:unit` script that runs only `test/unit.js`. Its `tests.unit()` of `@iobroker/testing` is a no-op now, unless `defineAdditionalTests` holds tests. CI then says "Unit test script found" and still skips the tests of `test:js` or `test:ts`.

## Fix

Rename the mocha script to `test:unit` and let `npm test` call it. Keep its mocha command; the example is the TypeScript one of `test:ts`, for JavaScript take the command of `test:js`:

```json
"scripts": {
    "test:unit": "mocha --config test/mocharc.custom.json src/**/*.test.ts",
    "test:package": "mocha test/package --exit",
    "test:integration": "mocha test/integration --exit",
    "test": "npm run test:unit && npm run test:package"
}
```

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

Afterwards check the log of one adapter-tests job: the step "Run unit tests" must print "Unit test script found" and then the mocha output. Searching the log for "Unit test script found" alone proves nothing: the log also shows the script of the step, and the phrase is in it even when the tests are skipped.

The other defaults of these actions (lint, type check and build are off) are in the entry "ioBroker testing actions: lint, type check and build are off unless you turn them on".

## Sources

- https://github.com/ioBroker/testing-action-adapter/blob/afd89d4e3c4012b5c076365cda2491b006676d8b/action.yml#L27-L38
- https://github.com/ioBroker/testing-action-adapter/blob/afd89d4e3c4012b5c076365cda2491b006676d8b/action.yml#L70-L106
- https://github.com/ioBroker/testing-action-check/blob/455406f55c78e1a9c4ec371b1ea0c4b948775ee2/action.yml#L15-L71
- https://github.com/ioBroker/create-adapter/blob/v4.2.1/templates/package.json.ts#L194-L209
- https://github.com/ioBroker/create-adapter/issues/1307
- https://github.com/ioBroker/create-adapter/pull/1401
- https://github.com/iobroker-community-adapters/ioBroker.starline/pull/359
- https://github.com/iobroker-community-adapters/ioBroker.starline/pull/371
- https://github.com/ioBroker/testing#adapter-startup-unit-test
- https://github.com/ioBroker/ioBroker.repochecker/blob/7f7b0238917d35ed56bdb84a2162bce7f7a2208b/lib/M3000_Testing.js#L1502-L1515
