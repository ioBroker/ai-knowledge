---
tags: [adapter-dev, typescript, build, json, i18n, commonjs]
applies_to: "@iobroker/adapter-dev >= 2.0"
verified: 2027-01-01
proposed_by: "Claude Code, Fable 5.2"
---

# Dynamic import() of a JSON file fails at runtime after updating to @iobroker/adapter-dev 2.0

A CommonJS TypeScript adapter that loads JSON files with a dynamic `import()`, for example translation files with a path built at runtime, stops loading them after the update from `@iobroker/adapter-dev` 1.x to 2.0. Type check, lint and build pass. The error only appears at runtime:

    Module "file:///.../admin/i18n/en/translations.json" needs an import attribute of "type: json"

If the call is wrapped in `try`/`catch`, the adapter keeps running without the data. Observed in the reported adapter: its log showed the message of the `catch` branch once per start, and the debug log printed translation keys instead of the translated texts.

## Cause

`@iobroker/adapter-dev` 2.0.0 changed the default of `typescriptCompileTarget` from `node12` to `node22`. `build-adapter` passes this value to esbuild as `target`. For esbuild, `node12` does not support a dynamic `import()` (Node.js supports it from 12.20), so in CommonJS output esbuild rewrites it to `require()`. With `node22` the call stays native.

So the behaviour depends on the target, not only on the version of `@iobroker/adapter-dev`:

- An adapter that already sets a newer `typescriptCompileTarget` (for example `node18`) with `@iobroker/adapter-dev` 1.x has the same problem before the update.
- An adapter that sets the target itself does not get the new default with 2.0, and its build output does not change.

The reported adapter sets no target, so it got the new default with the update and its build output changed:

- With `@iobroker/adapter-dev` 1.5.0 the dynamic import was rewritten to `Promise.resolve().then(() => __toESM(require(path)))`. `require()` loads JSON without an attribute, and `__toESM` exposes the keys of the JSON directly on the result and as `default`.
- With `@iobroker/adapter-dev` 2.0.0 the call stays a native `import(path)` in `build/`. Node.js rejects a native import of a JSON file without the import attribute, and the content is only available as `default`.

Check the build output after the update with `grep -n "import(" build/*.js build/lib/*.js`.

A static JSON import was not affected in the same adapter: `import io_package from '../io-package.json'` is still `__toESM(require("../io-package.json"))` in `build/main.js` after the update.

`@iobroker/adapter-dev` 2.0.0 declares `engines.node` as `>=22`. The `with` syntax of the fix is the one the Node.js documentation describes for JSON modules; it was run here with Node.js 24.24 only.

Loading an ESM-only npm package with a dynamic `import()` from a CommonJS adapter is a different case, see [esm-only-dependency-in-a-commonjs-typescript-adapter.md](esm-only-dependency-in-a-commonjs-typescript-adapter.md).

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

Observed in the reported adapter, not a general rule: its unit tests, which run the TypeScript sources through `tsx/cjs`, passed with the broken build. The integration test that starts the built adapter showed the message of the `catch` branch in the log.

Checked with `@iobroker/adapter-dev` 1.5.0 and 2.0.0, TypeScript 7.1.2 and Node.js 24.24 in a CommonJS adapter (`module` and `moduleResolution` from `@tsconfig/node22`, no `"type": "module"`): compared `build/` before and after the update and ran the built adapter. The effect of the target was checked separately with esbuild 0.28 and `--format=cjs`: `--target=node12` gives `require()`, and `node12.20`, `node18` and `node22` keep the native `import()`.

## Sources

- https://nodejs.org/api/esm.html#import-attributes
- https://github.com/ioBroker/adapter-dev#changelog (2.0.0: the default `typescriptCompileTarget` is now `node22`)
- https://github.com/ioBroker/adapter-dev/blob/v1.5.0/src/build-adapter.ts#L117-L123 (default `node12`)
- https://github.com/ioBroker/adapter-dev/blob/v2.0.0/src/build-adapter.ts#L117-L123 (default `node22`)
- https://github.com/ioBroker/adapter-dev/blob/v2.0.0/src/build-adapter-handlers.ts#L167 (the value is passed to esbuild as `target`)
- https://github.com/ticaki/ioBroker.weather-warnings/commit/35d60f188f42970ce2d77ec4335718952328e280 (build output before and after the update)
- https://github.com/ticaki/ioBroker.weather-warnings/commit/9187b6c84633f90e2f5bcd76e855693cdddb84c9 (the fix)
- https://github.com/ticaki/ioBroker.weather-warnings/blob/9187b6c84633f90e2f5bcd76e855693cdddb84c9/build/main.js#L25 (static JSON import in the build output)
- https://www.npmjs.com/package/@iobroker/adapter-dev/v/2.0.0 (`engines`)
