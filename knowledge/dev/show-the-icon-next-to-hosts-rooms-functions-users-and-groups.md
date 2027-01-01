---
tags: [react, admin, gui-components, icons, ux]
applies_to: "@iobroker/gui-components >= 10.0"
verified: 2026-12-29
proposed_by: "Claude Code, Opus 5.6"
---

# Show the icon next to hosts, rooms, functions, users and groups

Hosts, categories (enums such as rooms and functions), users and groups have their own picture in `common.icon` and often a `common.color`. The user chose them to recognise the item faster. A GUI of ioBroker that names one of them, in a list, a select, a button, a table, a dialog title or a "Do you want to delete ..." question, should show that picture in front of the name and not only the text.

## Where the picture comes from

- It is in the object itself: `system.host.*`, `enum.*`, `system.user.*`, `system.group.*`. The value is normally a data URL (`data:image/svg+xml;base64,...`), and it can be missing.
- If only the name or the ID of a host is known, `socket.getCompactHosts()` of the `AdminConnection` gives `_id`, `common.name`, `common.icon` and `common.color` of all hosts. The connection caches the answer, so every row of a list may call it. The keys are `system.host.<name>`, while many places know a host only as `<name>` (`common.host` of an instance): add the prefix before comparing.
- `getUsers()`, `getGroups()` and `getEnums()` return the full objects.

## What to use

`@iobroker/gui-components` has ready components. Do not write a new one for the simple cases:

- `TextWithIcon`: icon, name and color of one object. `value` is the object or its ID, then `list` holds the objects; `removePrefix` is added to a short ID.
- `SelectWithIcon`: a select with icons. `list` holds the objects, `value` is the ID. With `removePrefix`, `value` may be the short ID, and the prefix is removed from the ID that `onChange` delivers.
- `Icon`: only the picture. It draws an SVG data URL inline and shows a value of one or two characters as text (emoji).

In jsonConfig the types `room` and `func` show the icons by themselves.

## Pitfalls

- Many host icons are dark drawings on a transparent background and cannot be seen in the dark themes. Put them on a white plate, as the host selector of admin does. An SVG with `currentColor` follows the text color.
- Always have a fallback for a missing icon and for one that cannot be loaded (`onError`), else the names in a list are not aligned or a broken picture is shown. In lists, `reserveIconSpace` of `TextWithIcon` keeps the space of a missing icon free.
- `SelectWithIcon` reads `list` only in its constructor. Render it only after the list is loaded, or change its `key` when the list changes.
- The name stands next to the picture, so the picture is decoration. `Icon` drops an empty `alt` (`alt={props.alt || undefined}`) and has no prop `aria-hidden`, so put it into `<span aria-hidden="true">`. For your own `<img>`, `alt=""` is right.
- A native `<option>` and a plain string for `title` or `confirm()` cannot hold a picture. Use the MUI `Select`, `Tooltip` and `Dialog`.

## Example

```tsx
import { Storage as StorageIcon } from '@mui/icons-material';
import { type AdminConnection, Icon, SelectWithIcon, TextWithIcon } from '@iobroker/gui-components';

// one host, known by its name
const hosts = await socket.getCompactHosts();
const icon = hosts.find(item => item._id === `system.host.${hostName}`)?.common.icon;

{icon ? (
    <span aria-hidden="true">
        <Icon
            src={icon}
            style={{ width: 20, height: 20, padding: 1, boxSizing: 'border-box', borderRadius: 3, background: '#fff' }}
        />
    </span>
) : (
    <StorageIcon style={{ width: 20, height: 20 }} />
)}
{hostName}

// the owner of an object
<TextWithIcon value="system.user.admin" list={users} lang={lang} themeType={themeType} />

// choose a room
<SelectWithIcon t={t} lang={lang} themeType={themeType} list={rooms} value={room} onChange={setRoom} />
```

## Sources

The repository ioBroker/adapter-react-v5 contains the package `@iobroker/gui-components`.

- https://github.com/ioBroker/adapter-react-v5/blob/555950a20159ebd534528beef8f5b34467ed0828/src/Components/TextWithIcon.tsx#L30-L165
- https://github.com/ioBroker/adapter-react-v5/blob/555950a20159ebd534528beef8f5b34467ed0828/src/Components/SelectWithIcon.tsx
- https://github.com/ioBroker/adapter-react-v5/blob/555950a20159ebd534528beef8f5b34467ed0828/src/Components/Icon.tsx#L129-L240
- https://github.com/ioBroker/ioBroker.js-controller/blob/5b02e07a546d6d5f424d54bbb7aa99c752b9eab2/packages/types-dev/objects.d.ts#L400
- https://github.com/ioBroker/socket-client/blob/a7160418aad0992e10cab8b3dd834eb2fa6834bd/src/AdminConnection.ts (`getCompactHosts` with the cacheKey `hostsCompact`, `getUsers`)
- https://github.com/ioBroker/ioBroker.admin/blob/0e6d32bc9/src-admin/src/components/HostSelectors.tsx
- https://github.com/ioBroker/ioBroker.docs/blob/HEAD/docs/en/dev/adapterjsonconfig.md (jsonConfig types `room` and `func`)
