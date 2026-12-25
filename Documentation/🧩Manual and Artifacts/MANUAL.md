# Portal Buddy — user manual

← [Wiki home](../README.md)

This manual is in ASD-STE100 Simplified Technical English.

## Purpose

Use this app to carry a signal from one schematic sheet to another. You set the portal tag, the target sheet, tag and zone, and the channels in the bundle.

## Before you start

- Use a current web browser.
- Serve the files from a web server. The browser does not load the modules from a `file:` address.

## Start the app

1. In the APK.audio OS, open the **Design** group.
2. Select **Portal & Off-Page Connector Buddy**.

As an alternative, open `index.html` through your web server. The app then runs standalone.

Inside the CAD, **Save** puts the block in the drawing. Standalone, **Save** writes files to your computer.

## The screen

![Portal Buddy](../%F0%9F%93%B8Shots/portal.png)

*Screenshot of `index.html` served standalone: no CAD and no message broker. The sample portal bundles four channels.*

| Area | Contents |
|---|---|
| Top bar | Paired or Dangling badge, Open Model, Save & Return, close |
| Left card | Portal tag, label, direction, shape, sheets, zones and signal |
| Right card | Link drawing and the channel table |

## Operate the app

### Make a link

1. Type the portal tag and label.
2. Select the direction and the symbol shape.
3. Type the source sheet and zone.
4. Type the target sheet, zone and tag.
5. Make sure that the badge shows **Paired**.

### Edit the channels

1. Select **+ Add Bundled Channel**.
2. Type the name and format.
3. To delete a channel, select the cross on its row.

### Save and open

1. Select **Save & Return**.
2. Select **Open Model** to read a `.ifc` or `.json` file.

## Troubleshooting

| Problem | Cause | Action |
|---|---|---|
| The badge shows **Dangling** | The target sheet or target tag is empty | Type both values. |
| A card says the file cannot be read | The file is not JSON, or is not a model of this app | Select a file that this app saved. |
| The other end does not change | This app edits one block only | Open the companion portal and edit it. |

## Limits

- The app does not check that the target portal exists.
- A portal is a drawing symbol, not equipment.
- A channel has no connector type.
