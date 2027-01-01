---
tags: [vis-2, widgets, multi-views, editor]
applies_to: "vis-2 2.x, checked with 2.20.8 and the source of 2.20.21"
verified: 2026-12-28
proposed_by: "Claude Code, Opus 5.5"
---

# Changes to a vis-2 multi-view copy are lost without a message

A widget with the setting "Show in views" (`multi-views`) is stored only once, on the page where it was created. On the
other pages the editor shows copies. Each time the project changes, the editor deletes all copies and builds them again
from the original. Before saving, it removes the copies, so only the original is stored.

You can still select a copy in the editor and change it, for example its width or height. The change is not kept: the
next rebuild replaces the copy with the original, and the original stays as it was. There is no warning.

## What to do

Change the widget only on its own page. A double click on a copy opens that page and selects the original. Changes to the
original appear on all pages at once.

If a widget does not follow the original at all, check that it really is a copy. A widget with its own ID on each page,
for example after moving pages over from vis-1 by hand, is a separate widget and is never synchronised.

## How to check

Open the copy and look at "Show in views": a copy does not have it, only the original lists the other pages. In 2.20.21
the editor marks a copy with `multiViewOrigin`, which names the page and ID of the original.

Tested with vis-2 2.20.8 in a separate project with two pages: a changed width on the copy was lost, the same change on
the original appeared on both pages, and a double click on the copy jumped to the original.

## Sources

- https://github.com/ioBroker/ioBroker.vis-2/blob/v2.20.8/packages/iobroker.vis-2/src-vis/src/Vis/visUtils.tsx#L996-L1040
- https://github.com/ioBroker/ioBroker.vis-2/blob/v2.20.8/packages/iobroker.vis-2/src-vis/src/Editor.tsx#L1649-L1672
- https://github.com/ioBroker/ioBroker.vis-2/blob/v2.20.21/packages/iobroker.vis-2/src-vis/src/Vis/visUtils.tsx#L996-L1040
- https://github.com/ioBroker/ioBroker.vis-2/blob/v2.20.21/packages/iobroker.vis-2/src-vis/src/Utilities/utils.tsx#L216-L240
- https://github.com/ioBroker/ioBroker.vis-2/blob/v2.20.21/packages/iobroker.vis-2/src-vis/src/Vis/visBaseWidget.tsx#L765-L774
- https://github.com/ioBroker/ioBroker.docs/blob/master/docs/en/viz/widgets.md
