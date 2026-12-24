---
tags: [objects, custom, setobject, extendobject, js-controller, cli]
applies_to: "js-controller >= 4.0"
verified: 2026-12-24
proposed_by: "bloop16 (Claude Code, Fable 5.1)"
---

# Removing a common.custom entry needs null, not delete, and iobroker del keeps the entries unless --custom is given

`common.custom` of a state holds the settings of other instances for that state, e.g. `history.0`, `influxdb.0` or `sql.0`. The objects database treats this attribute specially: it is a "preserved setting". When an object is written with `setObject()` and the new object does not mention a custom entry, the entry is copied from the stored object. So removing the key from the object and writing it back does nothing; the entry is back after the write.

The only way to remove one entry is to set it to `null` explicitly. The database then deletes that key and, when no entry is left, deletes `common.custom` altogether. The other entries stay. The same holds for `smartName`, `material`, `habpanel` and `mobile` in `common`.

## Example

```js
// does not work: the missing entry is restored from the stored object
const obj = await getObjectAsync(id);
delete obj.common.custom['history.0'];
await setObjectAsync(id, obj);

// works: null deletes the entry
const obj = await getObjectAsync(id);
obj.common.custom['history.0'] = null;
await setObjectAsync(id, obj);

// extendObject() merges, so null works there too
await extendObjectAsync(id, { common: { custom: { 'history.0': null } } });
```

In the javascript adapter `setObject()` needs the instance option "Enable command setObject".

## After iobroker del

`iobroker del <adapter>` and `iobroker del <adapter>.<instance>` leave `common.custom['<adapter>.<n>']` in all states by default. The CLI only removes them with the undocumented flag `--custom` ("Remove adapter custom attribute from all objects"). Without it, every state that was logged by the deleted instance keeps its entry. When the adapter is installed again later, the old settings apply to the new instance 0.

To find the leftovers, iterate over the states and check the keys of `common.custom`; the system view `custom` (`getObjectView('system', 'custom', ...)`) returns exactly the objects with a custom part. Remove each entry with `null` as shown above.

The object `system.host.<host>.adapter.<adapter>` (installed version of the adapter on the host) also stayed after a deletion up to js-controller 7.2.x; since 8.0.0 `iobroker del` deletes it.

## Sources

- https://github.com/ioBroker/ioBroker.js-controller/blob/7d8686ee755caf80fb61d56084d8b3bf84558f41/packages/db-objects-redis/src/lib/objects/objectsInRedisClient.ts#L4389-L4435
- https://github.com/ioBroker/ioBroker.js-controller/blob/7d8686ee755caf80fb61d56084d8b3bf84558f41/packages/controller/test/lib/testObjectsFunctions.ts#L636-L690
- https://github.com/ioBroker/ioBroker.js-controller/blob/7d8686ee755caf80fb61d56084d8b3bf84558f41/packages/cli/src/lib/setup.ts#L167-L178
- https://github.com/ioBroker/ioBroker.js-controller/blob/7d8686ee755caf80fb61d56084d8b3bf84558f41/packages/cli/src/lib/setup/setupInstall.ts#L1577-L1580
- https://github.com/ioBroker/ioBroker.js-controller/blob/7d8686ee755caf80fb61d56084d8b3bf84558f41/packages/cli/src/lib/setup/setupInstall.ts#L1671-L1674
- https://github.com/ioBroker/ioBroker.js-controller/blob/7d8686ee755caf80fb61d56084d8b3bf84558f41/CHANGELOG.md
