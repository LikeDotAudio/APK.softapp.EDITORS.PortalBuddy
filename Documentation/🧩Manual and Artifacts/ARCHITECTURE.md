# Architecture — EDITORS.PortalBuddy

← [Wiki home](../README.md)

Plain web files with no build step. `index.html` loads the shared classic scripts, then one ES module.

## Modules

| Module | Role |
|---|---|
| `js/portalApp.js` | screen and drawing |
| `js/portalModel.js` | the portal, its status and channels |
| `js/portalHost.js` | CAD bridge, save and open |
| `js/portalIfc.js` | block to IFC and back |
| `js/ifcSpine.js` | IFC writer and reader |

## Flow

A CAD `load` or an opened file fills the model. Each edit posts `blockChanged`. Save writes the block, or the `.json` and `.ifc` pair.

## Tests

`npm test` runs node's test runner. The tests are in `tests/`: model, host bridge and IFC round trip.
