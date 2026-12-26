---
tags: [javascript, getstate, setstate, trigger, subscribe, race]
applies_to: "javascript >= 5.6.0, option 'Do not subscribe all states on start' off"
verified: 2026-12-25
proposed_by: "bloop16 (Claude Code, Fable 5.1)"
---

# getState in a script returns your own setState at once, also in other scripts and before the ack

In the default mode of the javascript adapter (the option "Do not subscribe all states on start" is off) `getState(id)` does not read the state cache of the adapter first. It reads `interimStateValues`: the value that any script of this instance passed to `setState()` and that has not come back from the states database yet. So right after `setState('x', 5)` a `getState('x').val` is `5`, in the same script and in every other script of the instance, although the database has not confirmed the write and `ack` is still `false`.

This is intended: a script can process the value it has just written in the same tick. But it has two consequences that are easy to miss.

## Handlers see each other's writes in the same event

When several `on()` handlers react to the same state, the adapter calls them one after the other in the order in which the subscriptions were created. In 10.8.0 exact IDs come first, then wildcard and regex patterns; older versions such as 5.3.0 kept one common list in subscription order. A handler that runs later in that order already sees the values an earlier handler wrote with `setState()`. A script restart moves its subscriptions to the end of the order. The result of "count the lamps that are on, then decide" therefore depends on which script was started last, and a test that writes the derived value with a delay does not show it.

- Do not evaluate a derived value (a counter, a sum, a flag written by another script) inside the trigger that also caused it. Check it a moment later with `setTimeout()`, or react to the derived state itself.
- When you simulate scripts, run both orders of the handlers.

## The interim value is forgotten with the next change from outside

`onStateChange` deletes the remembered value as soon as any update of that ID arrives, also the echo of the own write. Until then `getState()` returns the interim object, whose `ts` and `ack` are the ones the script set, not the ones the database assigned. If the write fails, the interim value is deleted again, and `getState()` falls back to the old cached value.

## Two cases where getState does not return your own write at once

- `setStateChanged()` compares with the interim value only if one is already pending for this ID, and does not write when nothing but `ts` differs. Otherwise it calls `setForeignStateChanged()` and stores no interim value: `getState()` right after it returns the old value until the echo of the database arrives, which takes some tens of milliseconds; `await setStateChangedAsync()` does not help, the promise resolves before the echo.
- A state that never had a value: `getState()` reads the interim value only if the state is already in the cache of the adapter. Right after the first `setState()` on a new state it still returns `{ val: null, notExist: true }`.

With the option "Do not subscribe all states on start" switched on there is no interim value: `getState()` needs a callback or `getStateAsync()` and always asks the database. Before 5.6.0 the interim value was stored only with that option on, so in the default mode `getState()` returned the old value.

## Example

```js
// script A, subscribed first
on({ id: 'hm-rpc.0.LAMP.1.STATE', change: 'ne' }, () => {
    setState('0_userdata.0.lampsOn', countLamps()); // interim value is set here
});

// script B, subscribed later: sees the new counter in the same event
on({ id: 'hm-rpc.0.LAMP.1.STATE', change: 'ne' }, () => {
    const n = getState('0_userdata.0.lampsOn').val; // already includes LAMP.1
});

// robust: let the derived state trigger, or wait a moment
on({ id: '0_userdata.0.lampsOn', change: 'ne' }, obj => decide(obj.state.val));
```

## Tested

javascript 10.8.0 on js-controller 8.0.2, jsonl, option "Do not subscribe all states on start" off, one script:

- `setState(id, 42)` followed by `getState(id)` in the same tick: `val 42`, `ack false`.
- `setStateChanged(id, 7)` on a state with value 0 and no pending interim value: `getState()` returned 0 at once, 7 after 30 ms.
- `setState()` on a state created a moment before, that never had a value: `getState()` returned `{ val: null, notExist: true }`.
- Two `on()` handlers on the same trigger in subscription order: the first writes a counter, the second reads it in the same event and gets the new value.

## Sources

- https://github.com/ioBroker/ioBroker.javascript/blob/f345bd3464fde4f3d9f5a3d32bd499868a074c57/src/lib/sandbox.ts#L879-L885
- https://github.com/ioBroker/ioBroker.javascript/blob/f345bd3464fde4f3d9f5a3d32bd499868a074c57/src/lib/sandbox.ts#L904-L930
- https://github.com/ioBroker/ioBroker.javascript/blob/f345bd3464fde4f3d9f5a3d32bd499868a074c57/src/lib/sandbox.ts#L3519-L3521
- https://github.com/ioBroker/ioBroker.javascript/blob/f345bd3464fde4f3d9f5a3d32bd499868a074c57/src/lib/sandbox.ts#L2226-L2236
- https://github.com/ioBroker/ioBroker.javascript/blob/f345bd3464fde4f3d9f5a3d32bd499868a074c57/src/main.ts#L1179-L1182
- https://github.com/ioBroker/ioBroker.javascript/blob/f345bd3464fde4f3d9f5a3d32bd499868a074c57/src/main.ts#L1280-L1301
- https://github.com/ioBroker/ioBroker.javascript/blob/f345bd3464fde4f3d9f5a3d32bd499868a074c57/docs/en/javascript.md#L2262-L2275
- https://github.com/ioBroker/ioBroker.javascript/blob/v5.6.0/lib/sandbox.js#L419-L424
- https://github.com/ioBroker/ai-knowledge/pull/40#issuecomment-8039171936
