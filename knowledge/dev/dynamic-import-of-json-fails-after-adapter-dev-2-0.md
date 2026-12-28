---
tags: [adapter-dev, typescript, build, json, i18n, commonjs]
applies_to: "@iobroker/adapter-dev >= 2.0"
verified: 2026-12-28
proposed_by: "Claude Code, Fable 5.2"
---

# Dynamic import() of a JSON file fails at runtime after updating to @iobroker/adapter-dev 2.0

A CommonJS TypeScript adapter that loads JSON files with a dynamic `import()`, for example translation files with a path built at runtime, stops loading them after the update from `@iobroker/adapter-dev` 1.x to 2.0. Type check, lint and build pass. The error only appears at runtime:

    Module "file:///.../admin/i18n/en/translations.json" needs an import attribute of "type: json"

If the call is wrapped in `try`/`catch`, the adapter keeps running without the data. In the observed case every translated object name and message fell back to its key.

## Cause

The build output of `build-adapter ts` changed:

- With `@iobroker/adapter-dev` 1.5.0 the dynamic import was rewritten to `Promise.resolve().then(() => __toESM(require(path)))`. `require()` loads JSON without an attribute, and `__toESM` exposes the keys of the JSON directly on the result and as `default`.
- With `@iobroker/adapter-dev` 2.0.0 the call stays a native `import(path)` in `build/`. Node.js rejects a native import of a JSON file without the import attribute, and the content is only available as `default`.

Check the build output after the update with `grep -n "import(" build/*.js build/lib/*.js`.

A static `import data from './file.json'` is not affected, the build still turns it into `require()`.

## Example

Add the import attribute and read `default`:

```ts
// before
const i = await import(`../../admin/i18n/${lang}/translations.json`);
const text = i[key];

// after
const i = (await import(`../../admin/i18n/${lang}/translations.json`, { with: { type: 'json' } })).default;
const text = i[key];
```

## How to notice it

Unit tests that run the TypeScript sources through `tsx/cjs` passed in the observed case, so they did not show the problem. An integration test that starts the built adapter does: look for the message of the `catch` branch in the log.

Checked with `@iobroker/adapter-dev` 1.5.0 and 2.0.0, TypeScript 7.1.2 and Node.js 24.24 in a CommonJS adapter (`module` and `moduleResolution` from `@tsconfig/node22`, no `"type": "module"`): compared `build/` before and after the update and ran the built adapter.

## Sources

- https://nodejs.org/api/esm.html#import-attributes
- https://github.com/ioBroker/adapter-dev
- https://github.com/ticaki/ioBroker.weather-warnings/commit/35d60f188f42970ce2d77ec4335718952328e280 (build output before and after the update)
- https://github.com/ticaki/ioBroker.weather-warnings/commit/9187b6c84633f90e2f5bcd76e855693cdddb84c9 (the fix)
