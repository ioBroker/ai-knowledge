---
tags: [jsonconfig, qrcode, visu-app, cloud, sendto]
applies_to: "checked with cloud 7.2.0, iot 7.2.3, admin 8.5.4"
verified: 2026-12-31
proposed_by: "Claude Code, Fable 5.2"
---

# How an adapter shows the QR code of the ioBroker Visu app

The ioBroker Visu app (iOS, Android) is set up by scanning a QR code. admin, web and iot show one for a web
instance. An adapter that serves its own visualization can show the same code for its own port with the jsonConfig
element `qrCodeSendTo`: it sends a command to the instance and shows the answer string as a QR code.

## What the code contains

Base64 of one line:

    iotConfig|port:<port>|ips:<address>/<netmask>,...|cu:<ioBroker.pro login>|cp:<ioBroker.pro password>|https:<true|false>|auth:<true|false>

- `port`, `https`, `auth`: the web server the app opens in the local network.
- `ips`: the address the server is bound to. Bound to `0.0.0.0`, the external IPv4 addresses of
  `system.host.<host>.native.hardware.networkInterfaces`. The order matters: the iPhone app takes the first
  address, the Android app the first one in its own network. admin therefore leaves out the networks of containers
  and virtual machines and puts private addresses first.
- `cu`/`cp`: the account for the way in from outside. Both may be empty, the code then only describes the local
  network. The app signs in at iobroker.pro with login and password, so a cloud instance that only works with its
  APP-KEY has no account for the code.
- admin appends `|lu:<user>|lp:<password>` (encoded as in a URL) for a web server with login. An app that does not
  know them ignores them.

There is no field for the application. The user chooses it in the app after the scan.

## Where the account comes from

`login` and `pass` are `protectedNative` of cloud and iot: the GUI of admin can read them, the backend of another
adapter cannot. A running cloud instance builds the whole line when it is asked with the command `qrCode`.

Check first which server the instance uses, because `qrCode` does not. With `server: 'iobroker.net'` it puts the login
and password of iobroker.net into the code, but the app signs in only at iobroker.pro. The settings of cloud hide the
QR code in this case, and admin skips such an instance. So read `system.adapter.cloud.<n>` and ask the instance only
if `native.useCredentials` is not `false` and `native.server` is empty or `iobroker.pro`:

    const cloud = await adapter.getForeignObjectAsync('system.adapter.cloud.0');
    const usesPro =
        !!cloud?.common.enabled &&
        cloud.native.useCredentials !== false &&
        (!cloud.native.server || cloud.native.server === 'iobroker.pro');

    let code;
    if (usesPro) {
        try {
            const answer = await adapter.sendToAsync(
                'cloud.0',
                'qrCode',
                { instance: adapter.namespace },
                { timeout: 5000 },
            );
            code = typeof answer === 'string' ? answer : undefined; // an object is { error }
        } catch {
            // no answer: the instance does not run
        }
    }
    code ??= buildLocalCode(); // your own function: the same line with empty cu and cp, as base64

cloud reads `bind`, `port`, `auth` and `secure` from `system.adapter.<instance>.native`, so the adapter needs
settings with these names. The answer is the base64 string or `{ error }`: `error_ssl` (`auth` and `secure` are both
set), `error_credentials`, `error_no_web`. Without a running cloud instance that uses iobroker.pro, or on an error,
build the line yourself with empty `cu` and `cp`. iot has no such message: its settings build the line in the browser.

## Pitfall

With an account the line carries the ioBroker.pro password, and base64 is no encryption. Answer your own command only
to `system.adapter.admin.*` (`obj.from`), do not log the answer, and let jsonConfig ask for the code on a click only
(`sendFirstByClick`).

## Sources

- https://github.com/ioBroker/ioBroker.cloud/blob/4dce491f449e68afeff743026d7f355ec3210ef9/src/main.ts#L494-L567
- https://github.com/ioBroker/ioBroker.cloud/blob/4dce491f449e68afeff743026d7f355ec3210ef9/src/main.ts#L686-L700
- https://github.com/ioBroker/ioBroker.cloud/blob/4dce491f449e68afeff743026d7f355ec3210ef9/io-package.json#L172-L176
- https://github.com/ioBroker/ioBroker.cloud/blob/4dce491f449e68afeff743026d7f355ec3210ef9/admin/jsonConfig.json#L150-L176
- https://github.com/ioBroker/ioBroker.iot/blob/386960f7bcddabe6d808889b81d7e0afbf064b01/io-package.json#L257-L260
- https://github.com/ioBroker/ioBroker.iot/blob/386960f7bcddabe6d808889b81d7e0afbf064b01/src-admin/src/Tabs/Options.tsx#L210
- https://github.com/ioBroker/ioBroker.web/blob/ec2208c2e14af72c4d754ed8d6a96ca5dfd57f96/src-admin/src/Components/visuPayload.ts
- https://github.com/ioBroker/ioBroker.admin/blob/01bba373f1a2c72be1bcb33d55bb463117351d55/src-admin/src/helpers/visuApp.ts
- https://github.com/ioBroker/ioBroker.docs/blob/eeb5e6260f80c715542a90aa98d7cddc644abc78/docs/en/dev/adapterjsonconfig.md#qrcodesendto
- https://github.com/ioBroker/ioBroker.docs/blob/eeb5e6260f80c715542a90aa98d7cddc644abc78/docs/en/cloud/app.md
