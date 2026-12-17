---
tags: [states, setstate, statechange, echo, js-controller]
verified: 2026-12-17
proposed_by: "ticaki (Claude Code, Opus 5.5)"
---

# stateChange can arrive before your own setState resolves

An adapter that subscribes to a state it also writes gets a `stateChange` event for its own write. The order of this event and the resolved `setState` promise (or its callback) is not guaranteed: no version of js-controller and no database promises it. Code that runs after `await this.setState(...)` may therefore run too late for the event handler.

The reason is that the two travel on different connections. The answer to `setState` comes over the command connection to the states database, the event over a second connection that carries only the subscriptions. Nothing keeps the order across two connections. This holds for jsonl too: its server speaks the Redis protocol, and the adapter uses the same client with the same two connections. The order in which the server writes to the two connections only changes how often the event comes first.

With one write at a time the order usually looks stable with the jsonl database (js-controller 7.2 and 8.0.0 or later), so a test does not show the problem. It appears as soon as two writes are in flight, e.g. when two messages of a device arrive together. In the betas of 8.0.0 before the fix in beta.10 (ioBroker.js-controller#3720) the event came first in 249 to 495 of 600 single writes as well.

Measured with jsonl on Linux, client and states server in separate processes, two IDs written without waiting for the first write, 600 rounds:

| js-controller | 1st write: event first | 2nd write: event first |
|---|---|---|
| 7.2.5 | 5 of 600 | 599 of 600 |
| 8.0.2 | 0 of 600 | 600 of 600 |

Other setups are not safe either. With two writes in flight and js-controller 8.0, the event of the 2nd write came first in 41 and 52 of 600 rounds with jsonl under Windows, and in 60 and 62 of 600 rounds with Redis 7.0.15 under Linux. With a single write and js-controller 8.0 it came first in none of 600 in both setups. With Redis and js-controller 7.2.5 the event came first in 59 of 600 writes even with a single write at a time.

## What goes wrong

Typical case: an adapter forwards state changes to a broker or device and wants to skip the values it has just received from there. If it remembers the value after the write, the event handler does not know it yet and sends the value back. In the client mode of the mqtt adapter this led to endless echoes.

```js
// wrong: the event may be handled before the value is remembered
await this.setForeignStateAsync(id, value, true);
this.received.set(id, value);
```

## What to do

Remember the value before the write, and remove it again if the write fails:

```js
const entry = { value, ts: Date.now() };
const list = this.received.get(id) || [];
this.received.set(id, list);
list.push(entry);
try {
    await this.setForeignStateAsync(id, value, true);
} catch (e) {
    const index = list.indexOf(entry);
    index !== -1 && list.splice(index, 1);
    throw e;
}
```

Keep a list per ID instead of only the last value, because several values can be in flight. In `onStateChange` remove the matching entry, so that each received value suppresses exactly one echo, and ignore entries older than a short interval.

The same applies to any flag, cache or timer that `onStateChange` reads: set it before `setState`, not after it.

## Sources

- https://github.com/ioBroker/ioBroker.mqtt/issues/732
- https://github.com/ioBroker/ioBroker.mqtt/pull/733
- https://github.com/ioBroker/ioBroker.js-controller/pull/3720
- https://github.com/ioBroker/ioBroker.js-controller/blob/6106e08ba766eb92a14b7032380cfc4ccdba0ad6/packages/db-states-redis/src/lib/states/statesInRedisClient.ts#L278
- https://github.com/ioBroker/ioBroker.js-controller/blob/6106e08ba766eb92a14b7032380cfc4ccdba0ad6/packages/db-states-redis/src/lib/states/statesInRedisClient.ts#L602
