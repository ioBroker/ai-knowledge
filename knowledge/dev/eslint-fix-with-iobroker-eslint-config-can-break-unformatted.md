---
tags: [eslint, prettier, autofix, migration, refactoring]
applies_to: "@iobroker/eslint-config 2.3.4"
verified: 2026-12-26
proposed_by: "denis (Claude Code, Opus 5.6)"
---

# eslint --fix with @iobroker/eslint-config can break unformatted code: run Prettier first

When you move an older adapter to `@iobroker/eslint-config` and run `npm run lint -- --fix` on code that was never formatted with Prettier, the autofix can write files that no longer parse. ESLint prints `ESLintCircularFixesWarning: Circular fixes detected` and then parsing errors such as `'catch' or 'finally' expected` or `',' expected`. The files are already overwritten at that point.

Run Prettier alone first, then ESLint.

## Why

`@iobroker/eslint-config` turns on `prettier/prettier` and also `curly`, `brace-style` and `prefer-template` as errors. All of them have autofixes. ESLint applies the fixes of several rules to the same file in one pass. On unformatted code `prettier/prettier` changes many small places around the fixes of the other rules, and the combined result can have a brace or bracket too many or too few.

eslint-plugin-prettier documents this kind of problem for `arrow-body-style` and `prefer-arrow-callback`, and recommends separate runs of `eslint --fix` and `prettier --write` for large amounts of unformatted code.

Example from an old admin page. Before:

```js
if (M) M.updateTextFields();

} catch (err) {
```

After `eslint --fix`, with one closing brace too many:

```js
if (M) {
M.updateTextFields();
}
}
} catch (err) {
```

## What to do

```bash
git status                          # commit first, the autofix overwrites the files
npx prettier --write main.js lib    # your own source files, not all files
npx eslint -c eslint.config.mjs . --fix
npm run lint && npm run check && npm test
```

- Commit the pure formatting separately, so the reviewer can skip it.
- Pass only your own source files to Prettier. A whole folder also reformats Markdown in it, for example a license text of a third party.
- If `--fix` has already broken files, restore them with git and start again with Prettier. Do not repair the braces by hand: a file that parses again can still behave differently.

## Tested

With `@iobroker/eslint-config` 2.3.4, ESLint 9.39.5, eslint-plugin-prettier 5.5.7 and Prettier 3.10.3. The files `main.js` and `admin/index_m.js` of ioBroker.unifi-protect at commit `9297128` parse without errors. The number of parse errors after the autofix:

| Run | `main.js` | `admin/index_m.js` |
|---|---|---|
| `eslint --fix` directly | 4 | 3 |
| `prettier/prettier` off | 0 | 0 |
| `prefer-template` off | 0 | 3 |
| `curly` off | 4 | 0 |
| `brace-style` off | 4 | 0 |
| Prettier first, then `eslint --fix` | 0 | 0 |

So turning off a single one of the other rules does not help in general.

## Sources

- https://github.com/ioBroker/ioBroker.eslint-config/blob/0409d5dbdd07fb99f84d7f3f4e503f218c878bed/eslint.config.mjs#L53-L60
- https://github.com/prettier/eslint-plugin-prettier/blob/e6dd27a4e4015748b2e87c646be2c1a530789343/README.md#L111-L119
- https://github.com/prettier/eslint-plugin-prettier/issues/65
- https://github.com/iobroker-community-adapters/ioBroker.unifi-protect/blob/92971283a3d5d9e454a741f4007ab54d4a514a2b/main.js
- https://github.com/iobroker-community-adapters/ioBroker.unifi-protect/blob/92971283a3d5d9e454a741f4007ab54d4a514a2b/admin/index_m.js
