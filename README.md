# Za-PoiNt

Revit add-in for annotation & BIM automation, by Ashraf Al-ZaYat – Revit 2022–2027.

## Tools

- **Auto Tag** – scans the view (or the selection) by category, family and type and tags the devices with the tag type you choose, with no duplicate tags. Each tag keeps clear of other tags, devices and texts, and the tags of devices side by side line up.
  - **Circuits (Home Runs)** – draws the home run of each circuit from the device nearest its panel and tags it with the circuit tag. With **Wiring** on, it also joins the devices of each circuit with detail lines in the line style you choose (POWER N, EMERGENCY…): a shallow dip between devices side by side, the fewest turns otherwise, and a gap where it crosses another line.
  - **Cable Trays** – tags the cable trays along their runs; trays side by side get one stack of tags.
- **Arrange** – *Align* puts the selected tags and text notes on one line; *Smart Arrange* stacks them in one column with leaders that do not cross.
- **Room Tags** – lists the plans with their rooms (this model and linked models), creates the missing room tags and fixes the "?" tags.
- **Grid Bubbles** – lines up the grid bubbles outside the crop region, or shows / hides them, in the views you tick.
- **About** – the version, updates and the log folder.

Create Tags, Tag Cable Trays, Arrange and Room Tags also work in a federated model (devices, trays and rooms in linked models).

## Install

1. Download `Za-PoiNt-Setup-<version>.exe` from the [latest release](https://github.com/Ashraf-Al-ZaYat/Za-PoiNt/releases/latest).
2. Close Revit and run the setup – no administrator rights needed.
3. Open Revit: the tools are on the **Za-PoiNt** tab. **About > Check for updates** tells you when a newer version is out.
