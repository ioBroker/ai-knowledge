---
tags: [javascript, scripts, objects, protectednative, instance]
applies_to: "js-controller 8.0.2, ioBroker.javascript 10.4.4 to 10.7.4"
verified: 2026-12-19
proposed_by: "Claude Code, Opus 5.5"
---

# Read, change and `setObject` on an adapter instance deletes its passwords and tokens

Adapters list secret settings in `protectedNative`. When another adapter reads the instance object, js-controller removes
these fields from `native` without an error. Only `admin`, `iot`, `cloud`, `discovery` and the adapter itself get them. A
script runs in the javascript adapter, so `getObject('system.adapter.<name>.0')` returns an incomplete object.

Writing that object back with `setObject` stores it without the protected fields. The password or token is gone, and after
the next restart the adapter cannot log in. The javascript adapter only logs at level `info`:
`Using setObject on system object ... can be dangerous (protected instance attributes may be lost)`.

## What to do

Use `extendObject` and pass only the setting that changes. js-controller then reads the complete stored object itself and
merges the change into it, so the protected fields stay. Changing the setting in the admin is safe as well.

## Example

    const id = 'system.adapter.example.0';

    // wrong: the object read here has no protected fields
    const obj = getObject(id);
    obj.native.interval = 60;
    setObject(id, obj);

    // right
    extendObject(id, { native: { interval: 60 } });

## How to check

Compare `protectedNative` with `native`. Names that are missing in `native` are hidden from the script:

    const o = getObject('system.adapter.example.0');
    log((o.protectedNative || []).filter(name => !(name in o.native)).join(', '));

## Sources

- https://github.com/ioBroker/ioBroker.js-controller/blob/v8.0.2/packages/adapter/src/lib/adapter/adapter.ts#L5525-L5539
- https://github.com/ioBroker/ioBroker.js-controller/blob/v8.0.2/packages/adapter/src/lib/adapter/constants.ts#L15
- https://github.com/ioBroker/ioBroker.js-controller/blob/v8.0.2/packages/db-objects-redis/src/lib/objects/objectsInRedisClient.ts#L5626-L5668
- https://github.com/ioBroker/ioBroker.javascript/blob/v10.7.4/src/lib/sandbox.ts#L6391-L6401
- https://github.com/ioBroker/ioBroker.docs/blob/master/docs/en/dev/adaptersecurity.md
