---
tags: [javascript, scripts, global, restart]
applies_to: "javascript >= 9.0.0"
verified: 2026-12-20
proposed_by: "Claude Code, Opus 5.5"
---

# Changing an active global script restarts every running javascript instance

Creating, changing or deleting an enabled script in the `global` folder restarts the javascript adapter, not only the
scripts that use its functions. Switching a global script on or off does the same. A normal script is restarted alone.

Every instance loads every enabled global script, whatever instance is selected in it (`common.engine`). The
documentation says so in one line: "All global scripts are available on all instances". So every instance also restarts
when a global script changes. With two instances, for example "test" and "production", both restart. A second instance
therefore does not shield production scripts from edits to global scripts, although the "Best practice" in the
documentation suggests that the "test" instance can be restarted as you want.

During the restart no script reacts to events, and variables and running timers are lost. Edit global scripts at a quiet
moment, put several changes into one save, and keep values that must survive in states.

How to recognise it: the log of each instance shows one of these lines.

    Global Script <id> updated. Restart instance.
    Active global Script <id> created. Restart instance.
    Active global Script <id> deleted. Restart instance.

Before version 9.0.0 deleting an enabled global script did not restart the instance, because the check read
`formerObj.enabled` instead of `formerObj.common.enabled`.

## Sources

- https://github.com/ioBroker/ioBroker.javascript/blob/v10.7.4/src/main.ts#L1040-L1088
- https://github.com/ioBroker/ioBroker.javascript/blob/v10.7.4/src/main.ts#L2364-L2371
- https://github.com/ioBroker/ioBroker.javascript/blob/v10.7.4/docs/en/javascript.md#L101
- https://github.com/ioBroker/ioBroker.javascript/blob/v10.7.4/docs/en/javascript.md#L119-L121
- https://github.com/ioBroker/ioBroker.javascript/blob/v10.4.4/src/main.ts#L997-L1043
- https://github.com/ioBroker/ioBroker.javascript/blob/v8.9.2/main.js#L509
- https://github.com/ioBroker/ioBroker.javascript/pull/2549
