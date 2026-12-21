---
tags: [vis-2, bindings, widgets, images]
applies_to: "vis-2 2.x, checked with 2.20.19"
verified: 2026-12-21
proposed_by: "Claude Code, Opus 5.5"
---

# A vis-2 binding without a value yet is replaced by the text "undefined"

vis-2 replaces `{object.id}` in a widget attribute with the value of the state. A widget starts with an empty list of values
and applies its bindings before every value has arrived. A missing value is inserted as it is, so the attribute becomes the
text `undefined`. A state whose value is `null` gives the text `null`.

In a text this is usually visible for a moment only. Before vis-2 2.20.4 it could stay after switching views, until the state
changed again. In an image address it is a real request: the browser asks for a file named `undefined` next to the vis-2 page
and gets a 404 error. If the state never gets a value, the text and the broken image stay.

## What to do

Use a formula with a fallback instead of the plain binding, at least for image addresses, links and other attributes that
trigger something. An empty result loads nothing.

## Example

    plain:          {adapter.0.forecast.iconUrl}
    with fallback:  {u:adapter.0.forecast.iconUrl;u?u:''}

## Sources

- https://github.com/ioBroker/ioBroker.vis-2/blob/v2.20.19/packages/iobroker.vis-2/src-vis/src/Vis/visFormatUtils.tsx#L476-L483
- https://github.com/ioBroker/ioBroker.vis-2/blob/v2.20.19/packages/iobroker.vis-2/src-vis/src/Vis/visFormatUtils.tsx#L717
- https://github.com/ioBroker/ioBroker.vis-2/blob/v2.20.19/packages/iobroker.vis-2/src-vis/src/Vis/visRxWidget.tsx#L383-L385
- https://github.com/ioBroker/ioBroker.vis-2/blob/v2.20.19/CHANGELOG_OLD.md#2204-2026-10-23
- https://github.com/ioBroker/ioBroker.docs/blob/master/docs/en/viz/vis-2.md
