# Contracts — EDITORS.PortalBuddy

← [Wiki home](../README.md)

Each row names the code that keeps the contract. Line numbers are correct for the commit that wrote this page.

## Block format

`{type: "portal_link", id, portalTag, label, direction, shape, sourceSheet, sourceZone, targetSheet, targetTag, targetZone, status, signal, channels: [{index, name, format}]}` ([`js/portalModel.js:54`](../../js/portalModel.js#L54)). Standalone file names are `portal_<tag>.json` and `.ifc` ([`js/portalHost.js:12`](../../js/portalHost.js#L12)).

## IFC twin

Each end is an `IfcAnnotation` SYMBOL with `APK_SheetSeat` and `APK_Portal`. Each channel is an `IfcDistributionPort`. A paired channel joins its two ports with `IfcRelConnectsPorts`, source side relating ([`js/portalIfc.js:40`](../../js/portalIfc.js#L40), [`js/portalIfc.js:97`](../../js/portalIfc.js#L97)).

## Exports

`flowsOf(direction)` ([`js/portalIfc.js:32`](../../js/portalIfc.js#L32)), `savePortal` and `openPortal` ([`js/portalHost.js:35`](../../js/portalHost.js#L35)).

## CAD block bridge: `cad.like.audio/host@1`

The app sends and receives window messages with the CAD that frames it. The block type is `portal_link`.

| Direction | `type` | Fields | Kept by |
|---|---|---|---|
| to CAD | `editorReady` | `editor`, `blockType` | [`vendor/apk-softapp/apk-softapp.js:277`](../../vendor/apk-softapp/apk-softapp.js#L277) |
| to CAD | `blockChanged` | `block`, `meta` | [`vendor/apk-softapp/apk-softapp.js:281`](../../vendor/apk-softapp/apk-softapp.js#L281) |
| to CAD | `blockSave` | `editor`, `blockType`, `block`, `meta` | [`vendor/apk-softapp/apk-softapp.js:289`](../../vendor/apk-softapp/apk-softapp.js#L289) |
| to CAD | `editorClose` | `editor` | [`vendor/apk-softapp/apk-softapp.js:294`](../../vendor/apk-softapp/apk-softapp.js#L294) |
| from CAD | `load` | `block`, `meta` | [`vendor/apk-softapp/apk-softapp.js:257`](../../vendor/apk-softapp/apk-softapp.js#L257) |
| from CAD | `request` | none | [`vendor/apk-softapp/apk-softapp.js:262`](../../vendor/apk-softapp/apk-softapp.js#L262) |

The app takes a message only from `window.parent` at its own origin, with the same protocol string ([`vendor/apk-softapp/apk-softapp.js:254`](../../vendor/apk-softapp/apk-softapp.js#L254)). It never posts to `*`.

## Problem reports on the bus

A problem card also publishes a retained record on `APK.audio/System/Problems/{source}/{key}` and a log line on `APK.audio/System/Log/{source}/{level}` ([`vendor/apk-softapp/apk-softapp.js:1153`](../../vendor/apk-softapp/apk-softapp.js#L1153)). Without a broker the app sends nothing.

## Loaded scripts and shared contracts

| File | Origin |
|---|---|
| `/FrontEnd/shared/apk-bus.js` | the site root; not part of this repository |
| `vendor/apk-contracts/` | generated from the APK.audio `contracts/` tree |
| `vendor/apk-softapp/` | generated from `shared/apk-softapp/` ([`vendor/apk-softapp/apk-softapp.js:3`](../../vendor/apk-softapp/apk-softapp.js#L3)) |

## The app description

`APKSoftapp.describe()` declares the inputs, outputs and controls, and the **?** panel shows them ([`js/portalApp.js:40`](../../js/portalApp.js#L40)). The package script `npm test` runs the node test files.

## OS registration

`display.json` gives the name, icon and menu group to the OS ([`display.json:2`](../../display.json#L2)).

## External standards

| Standard | Use here |
|---|---|
| ISO 16739-1:2024 (IFC4X3_ADD2) | the `.ifc` twin of the saved model |

## Other contracts

| Item | Contract | Kept by |
|---|---|---|
| status | `Paired` when a target sheet and tag exist, else `Dangling`; derived, not written to IFC | [`js/portalModel.js:84`](../../js/portalModel.js#L84) |
| IFC flow by direction | Source: source to target; Destination: reversed; Bidirectional: `SOURCEANDSINK` | [`js/portalIfc.js:32`](../../js/portalIfc.js#L32) |
| property sets | `APK_SheetSeat.Sheet`, `APK_Portal` (Role, Zone, Shape, Direction, Signal), `APK_Terminal.TerminalId` | [`js/portalIfc.js:53`](../../js/portalIfc.js#L53) |
| IFC writer | `IfcWriter`, `readIfc`; fixed stamp `1970-01-01T00:00:00`; GlobalIds are uuid5 | [`js/ifcSpine.js:80`](../../js/ifcSpine.js#L80) |
| table | APKTable id `portalbuddy-channels` | [`js/portalApp.js:19`](../../js/portalApp.js#L19) |
| `vendor-ifc.mjs [--check]` | builds `vendor/apk-contracts/apk-ifc.js`; `--check` exits 1 when stale | [`scripts/vendor-ifc.mjs:47`](../../scripts/vendor-ifc.mjs#L47) |
| `validate-ifc.py` output | JSON per file: `file, schema, statements, first, pset_problems, connections, ids_failed, ports, oracle`; exit 1 on a problem | [`scripts/validate-ifc.py:61`](../../scripts/validate-ifc.py#L61) |

## Audit coverage

Line-by-line audit of the source. Files under `vendor/` and `Documentation/` are not included.

Read: js/portalModel.js, js/portalHost.js, js/portalIfc.js, js/portalApp.js, js/ifcSpine.js, scripts/validate-ifc.py, scripts/vendor-ifc.mjs, index.html lines 1-66.

Not read: the rest of index.html, display.json, package.json, css/theme.css, tests/*, README.md.

Rows above that concern the files that were not read were not re-checked.
