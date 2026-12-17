---
tags: [encryptednative, security, migration, updateconfig]
applies_to: "js-controller >= 3.0 (the problem), >= 5.0.12 (the migration with updateConfig)"
verified: 2026-12-18
proposed_by: "denis (Claude Code, Opus 5.5)"
---

# Adding encryptedNative to a released adapter turns stored plain-text passwords into garbage

## What happens

An adapter stored a secret as plain text in `native` and adds it to `encryptedNative` (and `protectedNative`) in a new version, as the repository checker asks for attributes like `password` or `token` (W1073, W1074). After the update, every instance that has a non-empty value stored works with garbage instead, and a login with it fails:

- On upgrade, `setupUpload` copies the new `protectedNative` and `encryptedNative` lists into the instance objects of the host. It merges `native` with `extendNative()`, which only adds missing attributes. The stored values stay as they are; nothing is encrypted.
- On start, the adapter decrypts every attribute of `encryptedNative` into `this.config`. `decrypt()` treats a value without the prefix `$/aes-192-cbc:` as the legacy format and runs `decryptLegacy()`, an XOR with the system secret. No error is thrown and nothing is logged: `this.config.password` is simply garbage.

The user has to enter the password again, unless the adapter migrates the stored value itself. Since ioBroker.docs#1035 the developer docs (`adaptersecurity.md`, `iopackage.md`) say this too and show the migration in short.

## Migration in the adapter

At start, before the secret is used, read the own instance object. A non-empty string without the prefix is plain text: use it, and store it encrypted with `updateConfig()`. js-controller restarts the instance after `updateConfig()`, so the migration runs once. Setting `this.config.password` lets the current run work until it is stopped.

```ts
const ENCRYPTED_PREFIX = '$/aes-192-cbc:';

// method of the adapter class
private async migratePassword(): Promise<void> {
    try {
        const instance = await this.getForeignObjectAsync(`system.adapter.${this.namespace}`);
        const stored: unknown = instance?.native?.password;
        if (typeof stored !== 'string' || !stored || stored.startsWith(ENCRYPTED_PREFIX)) {
            return;
        }
        const systemConfig = await this.getForeignObjectAsync('system.config');
        const secret: unknown = systemConfig?.native?.secret;
        if (typeof secret !== 'string' || !/^[0-9a-f]{48}$/.test(secret)) {
            // with such a secret, encrypt() writes the legacy format without prefix: it looks like plain text
            return;
        }
        this.config.password = stored;
        // pass every plain-text attribute of encryptedNative here (see Pitfalls); the instance restarts afterwards
        await this.updateConfig({ password: stored });
    } catch (e) {
        this.log.warn(`Cannot check whether the password is stored encrypted: ${String(e)}`);
    }
}
```

Call it at the beginning of `onReady()`. `this.config.password` needs `password: string` in the adapter's declaration of `ioBroker.AdapterConfig`.

## Pitfalls

- `updateConfig()` encrypts only since js-controller 5.0.12 (PR #2401, first released in 5.0.12). Up to 5.0.11 it wrote `this.config`, which is already decrypted, merged with `newConfig` back without encryption: the migration would store every attribute of `encryptedNative` as plain text. Require `js-controller >= 5.0.12` in `common.dependencies`.
- `updateConfig()` decrypts the stored `native`, merges `newConfig` and encrypts all attributes of `encryptedNative`. A plain-text attribute that is not in `newConfig` goes through decrypt (garbage) and is then stored encrypted as garbage. Pass every plain-text attribute of `encryptedNative` in `newConfig`.
- The prefix check cannot tell plain text from a value in the legacy format (XOR, no prefix), which `decrypt()` still reads correctly. `encrypt()` writes that format when the secret in `system.config` is not 48 hex digits; the snippet then leaves the value alone. Migrate only values that the old version stored as plain text: a value it encrypted itself with the legacy XOR would be destroyed.
- Unit test with a mocked adapter: let `getForeignObjectAsync()` return an instance object with plain text, and expect the login with that plain text and exactly one `updateConfig()` call. A second test with a `$/aes-192-cbc:` value expects no call.
- Integration test: `harness.changeAdapterConfig()` cannot store plain text. Since @iobroker/testing 6.1.0 it encrypts the attributes of `encryptedNative` in the legacy format without prefix, which the migration takes for plain text: the adapter then works with the encrypted string. Write the plain text into the instance object yourself through `harness.objects`.

## Sources

- https://github.com/ioBroker/ioBroker.repochecker/blob/7156745b36e014b419978126923d4e1d31cf9a5b/lib/M1000_IOPackageJson.js#L446-L499
- https://github.com/ioBroker/ioBroker.js-controller/blob/6106e08ba766eb92a14b7032380cfc4ccdba0ad6/packages/cli/src/lib/setup/setupUpload.ts#L714-L731
- https://github.com/ioBroker/ioBroker.js-controller/blob/6106e08ba766eb92a14b7032380cfc4ccdba0ad6/packages/cli/src/lib/setup/setupUpload.ts#L825-L833
- https://github.com/ioBroker/ioBroker.js-controller/blob/6106e08ba766eb92a14b7032380cfc4ccdba0ad6/packages/common-db/src/lib/common/tools.ts#L2684-L2722
- https://github.com/ioBroker/ioBroker.js-controller/blob/6106e08ba766eb92a14b7032380cfc4ccdba0ad6/packages/adapter/src/lib/adapter/adapter.ts#L13432-L13447
- https://github.com/ioBroker/ioBroker.js-controller/blob/6106e08ba766eb92a14b7032380cfc4ccdba0ad6/packages/adapter/src/lib/adapter/adapter.ts#L3107-L3154
- https://github.com/ioBroker/ioBroker.js-controller/pull/2401
- https://github.com/iobroker-community-adapters/ioBroker.starline/blob/v2.0.0/src/main.ts#L153-L178
- https://github.com/ioBroker/testing/blob/5e925abce782e0cfeebcfcff98dae1ad861fe1a2/src/tests/integration/lib/harness.ts#L75-L141
- https://github.com/ioBroker/testing/blob/5e925abce782e0cfeebcfcff98dae1ad861fe1a2/CHANGELOG.md#610-2026-09-06
