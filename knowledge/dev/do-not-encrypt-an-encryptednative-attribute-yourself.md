---
tags: [encryptednative, jsonconfig, table, js-controller, admin, migration]
applies_to: "js-controller >= 7.2.4, admin >= 8.1.0"
verified: 2026-12-25
proposed_by: "bloop16 (Claude Code, Fable 5.1)"
---

# Do not encrypt an encryptedNative attribute yourself: js-controller 7.2.4 decrypts nested names on start

An adapter that lists a nested name such as `hosts.password` (a column of a JSON config `table`) in `encryptedNative` must leave the encryption to Admin and js-controller. If the adapter encrypts the value itself on top, with `adapter.encrypt()` and an own marker, every password turns into garbage as soon as the user runs js-controller 7.2.4 or later. There is no error in the log; the login just fails, e.g. with `Invalid credentials` or `Missing '"'` from the mail server.

## Why adapters did this

Up to js-controller 7.2.2 the adapter start decrypted only top-level names: it checked `typeof this.config[attr] === 'string'`, and `this.config['hosts.password']` is undefined, so nested names were skipped. The Admin dialogs had the same limit until `@iobroker/json-config` 10.1.0 (Admin 8.1.0, 2026-10-07): a table column that reaches into `native` was stored as plain text. So a nested secret arrived in `this.config` exactly as stored, and the only way to store it encrypted was to do it in the adapter, as ioBroker.imap 0.4.0 did: `pw.password = '<LUCKY-ESA>' + this.encrypt(pw.password)` written back with `extendForeignObject()`, and the marker stripped again on start.

## What changed

- js-controller 7.2.4 (PR #3500, changelog line "Fixed encryption and decryption of arrays") resolves complex names on start with `decryptArray()`, through one array level. The README of js-controller says "since 7.2.3", but the commit is only contained in the tag v7.2.4.
- `decrypt()` treats every value that does not start with `$/aes-192-cbc:` as the legacy XOR format and returns garbage without throwing. `<LUCKY-ESA>$/aes-192-cbc:...` does not start with the prefix, so the adapter gets a string of unprintable bytes with CR and LF in it.
- Admin 8.1.0 and later encrypts the nested value on save and encrypts existing plain text with the next save. An adapter that still adds its own layer now stores the value encrypted twice. With the marker in front the start decryption returns garbage, as above. Without a marker (or after the marker was removed from the stored value) `this.config` holds a string that still starts with `$/aes-192-cbc:`.

## What to do

- New code: list the nested name in `encryptedNative` and `protectedNative`, require `js-controller >= 7.2.4` and `admin >= 8.1.0` in `common.dependencies` and `common.globalDependencies`, and do nothing else. `this.config.hosts[i].password` is plain text on start.
- Existing own encryption: migrate once on start. Remove the own marker and write the bare `$/aes-192-cbc:` value back with `extendForeignObject()`, as in the example. Do not pass the encrypted value to `updateConfig()`: it encrypts every attribute of `encryptedNative` without checking whether the value is already encrypted, so the value would be stored twice. `updateConfig()` is right only for plain text. Keep the old path only for js-controller < 7.2.4, as imap 0.4.1 does by comparing `common.installedVersion` of the host object with `7.2.4`.
- Be defensive: if a value in `this.config` still starts with `$/aes-192-cbc:` after start, it was stored twice; call `this.decrypt()` on it once. imap 0.5.0 does exactly that: it only removes the marker and leaves the second layer in the stored value, the start decryption of the controller hands over a `$/aes-192-cbc:` string, and the adapter decrypts it once more.
- Plain text that an Admin before 8.1.0 stored in a nested attribute is a separate case: see [adding-encryptednative-to-a-released-adapter-turns-stored-pl.md](adding-encryptednative-to-a-released-adapter-turns-stored-pl.md).
- Users of an affected adapter version have to update the adapter. Entering the password again does not help as long as the old version runs: imap 0.4.0 encrypts every stored value without the marker again on start and puts the marker in front, so the next start gets garbage again. Only if the login still fails after the update, enter the password again.

## Example

```js
// in onReady(), before the secrets are used
const obj = await this.getForeignObjectAsync(`system.adapter.${this.namespace}`);
let changed = false;
for (const host of obj.native.hosts || []) {
    if (typeof host.password === 'string' && host.password.startsWith('<MY-MARKER>')) {
        host.password = host.password.slice('<MY-MARKER>'.length); // now "$/aes-192-cbc:..."
        changed = true;
    }
}
if (changed) {
    await this.extendForeignObjectAsync(`system.adapter.${this.namespace}`, { native: obj.native });
    // the instance restarts, the controller decrypts hosts.password on the next start;
    // return here, this.config still holds the garbage of this run
    return;
}
```

## Tested

Test system with js-controller 8.0.2, Admin 8.4.3, imap 0.5.0, Node.js 24, jsonl, a fake IMAP server on localhost that records the `LOGIN` line:

- Host written with `iobroker object set` (which encrypts complex names since js-controller 8.0.0): the stored value is `$/aes-192-cbc:...`, the adapter leaves it untouched on start, and the login line is the plain password. This is the "do nothing else" case for new code.
- Password changed in the instance dialog of Admin: the object is written by `system.adapter.admin.0` with `$/aes-192-cbc:...` in the table row, and the adapter sends the new plain password after the restart.

## Sources

- https://github.com/ioBroker/ioBroker.js-controller/pull/3500
- https://github.com/ioBroker/ioBroker.js-controller/blob/7d8686ee755caf80fb61d56084d8b3bf84558f41/packages/adapter/src/lib/adapter/adapter.ts#L13434-L13447
- https://github.com/ioBroker/ioBroker.js-controller/blob/7d8686ee755caf80fb61d56084d8b3bf84558f41/packages/common-db/src/lib/common/tools.ts#L2718-L2721
- https://github.com/ioBroker/ioBroker.js-controller/blob/88516d65367580088327214bd9decedca77beea7/packages/adapter/src/lib/adapter/adapter.ts#L11677-L11690
- https://github.com/ioBroker/ioBroker.js-controller/blob/7d8686ee755caf80fb61d56084d8b3bf84558f41/README.md#complex-attribute-names-in-encryptednative-and-protectednative
- https://github.com/ioBroker/ioBroker.admin/blob/58c416a54709ea26e92b7c3588b32b8b49c9ddd4/packages/jsonConfig/README.md#L2303-L2304
- https://github.com/Lucky-ESA/ioBroker.imap/blob/296dbda1d54ed6b08605e976109d664f58e8cab6/main.js#L436-L444
- https://github.com/Lucky-ESA/ioBroker.imap/blob/1fbc66ef3ee94458bb44256debab1f49d3d592de/main.js#L456-L470
- https://github.com/Lucky-ESA/ioBroker.imap/blob/3772aad37ad5fff9e76ded2df5eafefaa4f8a6a6/main.js#L228-L235
- https://github.com/Lucky-ESA/ioBroker.imap/issues/279
