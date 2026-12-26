# Za-PoiNt

Revit add-in for annotation & BIM automation, by Ashraf Al-ZaYat – Revit 2022–2027.

## Tools

Za-PoiNt adds a **Za-PoiNt** tab to Revit with these buttons:

### Annotation

- **Auto Tag** – tags the devices of a view in one go: **Scan**, tick the groups, choose the tag type and click **Create Tags**. No device gets two tags, and the tags keep clear of each other. Also in this window:
  - **Home Runs** – draws and tags the home run of each power circuit; with **Wiring** on, it also joins the devices of each circuit with lines.
  - **Tag Cable Trays** – tags the cable trays along their runs; trays side by side get one stack of tags, and only the missing tags are added.
- **Arrange** – tidies the tags and text notes you select: **Align** puts them on one line, **Smart Arrange** stacks them in a neat column.
- **Room Tags** – finds the missing room tags and the "?" tags in your plans and fixes them in the views you tick, rooms in linked models included.
- **Grid Bubbles** – puts the grid bubbles in order in the views you tick: lines them up outside the crop region, shows or hides each side, moves overlapping bubbles apart and centres the views on their sheets.

Create Tags, Tag Cable Trays, Arrange and Room Tags also work with linked models.

### View

- **3D Box** – drag a rectangle on a plan: a 3D view of just that area opens, from just below its floor slab up to the next level.
- **Quick Section** – draw a line on a plan and click the side to look at: a section of that floor opens; closing its tab deletes it.

### Za-PoiNt

- **About** – the version, the logs and updates: when the Z shows a red **!**, click **Update now** – Revit stays open.

## Install

1. Download `Za-PoiNt-Setup-<version>.exe` from the [latest release](https://github.com/Ashraf-Al-ZaYat/Za-PoiNt/releases/latest).
2. Close Revit and run the setup – no administrator rights needed.
3. Open Revit: the tools are on the **Za-PoiNt** tab.
