---
tags: [javascript, scripts, trigger, types]
applies_to: "javascript >= 7.0.0"
verified: 2026-12-20
proposed_by: "Claude Code, Opus 5.5"
---

# A trigger with `val: true` never fires when the state holds the number 1

`on({ id, val })` compares with `===`, without type conversion. The documentation only says that the new value "must be
equal to given one". A script with `val: true` stays silent when the state holds `1` or `"true"`. Nothing is logged, so
the script looks healthy. This is dangerous for alarms, because nobody notices until the alarm is needed.

Look at the value the state really holds, for example with `log(typeof getState(id).val)`, and use exactly that type.
If the type is not certain, subscribe without `val` and compare inside the callback.

The same holds for `valNe`, `oldVal`, `oldValNe` and for `change: 'eq'` and `change: 'ne'`: all of them compare with
`===` or `!==`. For `eq` the documentation even shows `state.val == oldState.val`, which is wrong.

## Example

    // does not fire for 1
    on({ id: 'adapter.0.detector.alarm', val: true }, () => log('alarm'));

    // fires for true and for 1
    on({ id: 'adapter.0.detector.alarm', change: 'ne' }, obj => {
        if (obj.state.val === true || obj.state.val === 1) {
            log('alarm');
        }
    });

## Sources

- https://github.com/ioBroker/ioBroker.javascript/blob/v10.7.4/src/lib/patternCompareFunctions.ts#L100-L103
- https://github.com/ioBroker/ioBroker.javascript/blob/v10.7.4/src/lib/patternCompareFunctions.ts#L58-L63
- https://github.com/ioBroker/ioBroker.javascript/blob/v10.7.4/src/lib/patternCompareFunctions.ts#L120-L148
- https://github.com/ioBroker/ioBroker.javascript/blob/v10.7.4/docs/en/javascript.md#L222
- https://github.com/ioBroker/ioBroker.javascript/blob/v10.7.4/docs/en/javascript.md#L230
- https://github.com/ioBroker/ioBroker.javascript/blob/v7.0.0/lib/patternCompareFunctions.js#L96-L100
- https://github.com/ioBroker/ioBroker.javascript/pull/2549
