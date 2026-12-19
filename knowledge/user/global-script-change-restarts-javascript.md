---
tags: [javascript, scripts, global, restart]
applies_to: "ioBroker.javascript 10.4.4 to 10.7.4"
verified: 2026-12-19
proposed_by: "Claude Code, Opus 5.5"
---

# Changing an active global script restarts every running javascript instance

Creating, changing or deleting an enabled script in the `global` folder restarts the javascript adapter, not only the
scripts that use its functions. Switching a global script on or off does the same. A normal script is restarted alone.

Each instance handles the change of a global script without looking at the instance selected in it
(`common.engine`). With two instances, for example "test" and "production", both restart. A second instance therefore
does not shield production scripts from edits to global scripts.

During the restart no script reacts to events, and variables and running timers are lost. Edit global scripts at a quiet
moment, put several changes into one save, and keep values that must survive in states.

How to recognise it: the log shows `Global Script ... updated. Restart instance.`, or the same with `created` or
`deleted`.

## Sources

- https://github.com/ioBroker/ioBroker.javascript/blob/v10.7.4/src/main.ts#L1042-L1090
- https://github.com/ioBroker/ioBroker.javascript/blob/v10.4.4/src/main.ts#L997-L1043
