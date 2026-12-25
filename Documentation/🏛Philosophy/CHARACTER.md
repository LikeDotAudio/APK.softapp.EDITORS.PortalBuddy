# Character — EDITORS.PortalBuddy

← [Wiki home](../README.md)

The most modest editor of the family. It knows that a portal is ink on a drawing and refuses to pretend that it is hardware.

## What it cares about

- No physical claim for a drawing device.
- A derived status that is never stored in the IFC.
- Source and target kept in a fixed order.

## Its voice

- "A portal is a drawing device, not equipment: the off-sheet connector a schematic carries a signal across" ([`js/portalIfc.js:6`](../../js/portalIfc.js#L6))
- "its symbols, and nothing physical is claimed:" ([`js/portalIfc.js:8`](../../js/portalIfc.js#L8))
- "SIGNAL, so no connector is claimed for it (the signal's words are APK_Portal.Signal)." ([`js/portalIfc.js:18`](../../js/portalIfc.js#L18))
- "Status (Paired | Dangling) is derived from the target and not written." ([`js/portalIfc.js:23`](../../js/portalIfc.js#L23))

## Odd choices and scars

- The status is computed from the target each time it changes ([`js/portalModel.js:25`](../../js/portalModel.js#L25)).
- A Bidirectional portal makes both ports SOURCEANDSINK and the source end still relates ([`js/portalIfc.js:22`](../../js/portalIfc.js#L22)).
