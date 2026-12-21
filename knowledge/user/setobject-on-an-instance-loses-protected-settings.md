---
tags: [javascript, scripts, objects, protectednative, instance]
applies_to: "js-controller >= 2.0, ioBroker.javascript >= 10.4.4"
verified: 2026-12-21
proposed_by: "Claude Code, Opus 5.5"
---

# Read, change and `setObject` on an adapter instance can delete its passwords and tokens

Adapters list secret settings in `protectedNative`. When another adapter reads the instance object or is told about a change
of it, js-controller removes these fields from `native` without an error. Only `admin`, `iot`, `cloud`, `discovery` and the
adapter itself get them. Scripts run in the javascript adapter, so they often get an incomplete object.

Writing that object back with `setObject` stores it without the protected fields. The password or token is gone, and after
the next restart the adapter cannot log in. The javascript adapter only logs at level `info`:
`Using setObject on system object ... can be dangerous (protected instance attributes may be lost)`.

## Why it does not always happen

`getObject(id)` without a callback reads the cache of the javascript adapter. At its start the adapter fills this cache with
`getObjectList`, which does not remove the protected fields, so the object is complete at first. As soon as the instance is
changed from outside the script, for example in the admin, or with `extendObject`, the incomplete object replaces it.
`getObject(id, callback)` asks js-controller, so the protected fields are missing. It also replaces the complete object in
the cache with this incomplete one. A script that worked in a test can therefore delete the password later.

Tested with js-controller 8.0.2 and a script in javascript 10.7.4: after a change from outside, and after a read with a
callback, `setObject` stored the instance without its password. In the source code, javascript 10.4.4 does the same.

## What to do

Change the settings of an instance in the admin. The documentation of the javascript adapter recommends this too.

If a script has to change an instance, for example to start or stop it, use `extendObject` and pass only what changes.
js-controller then reads the complete stored object itself and merges the change into it, so the protected fields stay.

`setObject` and `extendObject` work only when `Enable command "setObject"` is switched on in the settings of the javascript
adapter.

`extendObject` usually merges arrays by index, so a shorter list keeps the last entries of the old one: `[1, 2, 3]` extended
with `[9]` gives `[9, 2, 3]` (tested with js-controller 8.0.2). Change such a setting in the admin.

## Example

    const id = 'system.adapter.example.0';

    // wrong: the protected fields can be missing in the object read here
    const obj = getObject(id);
    obj.native.interval = 60;
    setObject(id, obj);

    // if it cannot be changed in the admin: the protected fields stay
    extendObject(id, { native: { interval: 60 } });

## How to check

Compare `protectedNative` with `native`. Use `getObject` with a callback, because it asks js-controller and not the cache. The
names it logs are missing in `native`, so `setObject` would delete them:

    getObject('system.adapter.example.0', (err, o) => {
        log((o.protectedNative || []).filter(name => !(name in o.native)).join(', '));
    });

## Sources

- https://github.com/ioBroker/ioBroker.js-controller/blob/v8.0.2/packages/adapter/src/lib/adapter/adapter.ts#L5525-L5539
- https://github.com/ioBroker/ioBroker.js-controller/blob/v8.0.2/packages/adapter/src/lib/adapter/adapter.ts#L13090-L13105
- https://github.com/ioBroker/ioBroker.js-controller/blob/v8.0.2/packages/adapter/src/lib/adapter/adapter.ts#L4764-L4785
- https://github.com/ioBroker/ioBroker.js-controller/blob/v8.0.2/packages/adapter/src/lib/adapter/constants.ts#L15
- https://github.com/ioBroker/ioBroker.js-controller/blob/v8.0.2/packages/db-objects-redis/src/lib/objects/objectsInRedisClient.ts#L5626-L5668
- https://github.com/ioBroker/ioBroker.javascript/blob/v10.7.4/src/main.ts#L2797-L2960
- https://github.com/ioBroker/ioBroker.javascript/blob/v10.7.4/src/lib/sandbox.ts#L3596-L3684
- https://github.com/ioBroker/ioBroker.javascript/blob/v10.7.4/src/lib/sandbox.ts#L6389-L6423
- https://github.com/ioBroker/ioBroker.javascript/blob/edfe1fb87b089720e3f043a7a3ed47e3dd0beb0d/docs/en/javascript.md#L908-L953
- https://github.com/ioBroker/ioBroker.docs/blob/master/docs/en/dev/adaptersecurity.md
