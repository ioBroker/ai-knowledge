---
tags: [vis-2, widgets, module-federation, vite, testing, dependencies]
applies_to: "@module-federation/vite 1.26.3 with vite-plugin-top-level-await 1.6.0"
verified: 2027-01-02
proposed_by: "denis (Claude Code, Opus 5.6)"
---

# vis-2 cannot load a widget set built with @module-federation/vite 1.26.3 and vite-plugin-top-level-await

A vis-2 widget set that is bundled with `@module-federation/vite` 1.26.3 **and** `vite-plugin-top-level-await` (tested with 1.6.0) builds without an error, but vis-2 cannot load it. All widgets of the set are missing in the editor and in the runtime. Each of the two packages works without the other one, and 1.26.2 works with the plugin.

## Symptom

The console of the browser shows one of these messages. The function or property in it changes with the build:

```
Cannot load widget system.adapter.<adapter>.0: TypeError: Cannot read properties of undefined (reading 'forwardRef')
The widget set "<adapter>" could not be loaded: ... Its widgets are missing; the adapter may have to be updated.
The widget set "<adapter>" could not be loaded: u is not a function. ...
```

Type check, lint and `vite build` are green.

## Cause

In the broken build the chunk with the shared modules (`...loadShare__shared-*.js`) imports `__tla` from the chunk `mf-runtime-*.js` and assigns all its exports (react and so on) only inside the promise `__tla` that `vite-plugin-top-level-await` generates. The chunks of the widgets import react from this chunk, but do not wait for that promise. They call e.g. `React.forwardRef` while the export is still `undefined`. In the build with 1.26.2 the chunk of the shared modules does not import `__tla` from another chunk.

## What was tested

With ioBroker.vis-2-widgets-energy (react 19, MUI 9, vite 8.4, `build.target: 'chrome81'`):

| `@module-federation/vite` | `vite-plugin-top-level-await` | Widget set loads |
|---|---|---|
| 1.25.3, 1.25.4, 1.26.0, 1.26.1, 1.26.2 | 1.6.0 | yes |
| 1.26.3 | 1.6.0 | no |
| 1.26.3 | removed | yes |

1.26.2 with the plugin and 1.26.3 with and without it were also tested in vis-2 2.21.0, the other versions in a small federation host in Chrome.

## Fix

Use one of these:

- Remove `vite-plugin-top-level-await` from `vite.config.ts` and `package.json`. The widget set of ioBroker.example does not use it either. In the tested build with the target `chrome81`, no chunk contained a top-level await without the plugin.
- Or keep the plugin and pin the exact version `"@module-federation/vite": "1.26.2"`. Not `^1.26.2` or `~1.26.2`: both install 1.26.3.

## The widget test does not notice it

The usual test with `@iobroker/vis-2-widgets-testing` loops over the widgets in the palette. If the widget set could not be loaded, `getListOfWidgets()` returns an empty array, the loop does nothing and the test passes. An automatic merge of a Dependabot pull request would then publish a broken set. Compare the number with the widgets in `io-package.json`:

```js
const assert = require('node:assert');
const { components } = require('../io-package.json').common.visWidgets.myWidgets; // the key of your widget set

const widgets = await helper.palette.getListOfWidgets(null, adapterName);
assert.strictEqual(
    widgets.length,
    components.length,
    `The palette shows ${widgets.length} of ${components.length} widgets`,
);
```

To check a run that is already green, search its log for `could not be loaded`.

## Sources

- https://github.com/ioBroker/ioBroker.vis-2-widgets-energy/pull/593
- https://github.com/ioBroker/ioBroker.vis-2-widgets-energy/actions/runs/53268577038
- https://github.com/ioBroker/ioBroker.vis-2-widgets-energy/blob/146f285/src-widgets/vite.config.ts
- https://github.com/ioBroker/ioBroker.vis-2-widgets-energy/blob/146f285/test/widgets.test.js
- https://github.com/ioBroker/ioBroker.example/blob/master/JavaScriptVIS/src-widgets/vite.config.ts
- https://github.com/module-federation/vite/releases/tag/1.26.3
