# G-Code Editor

A browser-based 3D G-code editor and preview tool for the Elegoo Neptune 4 Pro. Import existing G-code, edit it in a built-in text editor, and preview extrusion paths, travel moves, layers, and objects in 3D.

## Features

- Import `.gcode`, `.gco`, `.g`, `.nc`, and `.txt` files
- Edit G-code directly in the browser
- Render extrusion paths and travel moves in a 3D view
- Inspect individual layers and delete an entire layer
- Select, move, scale, rotate, reform, center, and delete objects
- Create boxes, curved boxes, text, circles, cylinders, pyramids, hexagons, and lines
- Generate solid or hollow shapes as G-code
- Configure four filament tools and insert `M600` filament swaps
- Automatically add `M600` swaps when the active tool changes
- Configure nozzle, bed, fan, layer, speed, and retraction values
- Add missing Neptune 4 Pro startup and shutdown commands automatically
- Add an end-of-print Z lift and nozzle cooldown sequence
- Read temperatures from imports and preserve existing slicer commands
- Flag potential overlaps using object bounding boxes
- Download edited files as `.gcode`
- Includes sample cube and spiral presets plus example G-code files

## Use the App

Open `index.html` in a modern browser, or serve the repository with a local static server:

```bash
python3 -m http.server 8000
```

Then visit <http://localhost:8000>.

You can also deploy the repository with the included `redeploy.yml` GitHub Actions workflow.

## Working with G-code

1. Click **Import G-code** to open a file.
2. Edit the G-code in the left-side editor.
3. Adjust nozzle, bed, fan, layer, speed, and retraction values in **Printer & Slicer Setup**.
4. Click **Render** to update the 3D preview and add missing setup commands.
5. Select objects in the viewport or from the **Bed Objects** list.
6. Use the tool ribbon to move, scale, rotate, reform, or delete objects.
7. Enter a filename and click **Download As .gcode** to save the result.

When **Auto Setup** is enabled, imports and downloads receive missing commands such as homing, positioning modes, extrusion reset, heater waits, and a configurable end-of-print Z lift and cooldown. Existing slicer commands and temperatures are preserved where present. The overlap indicator checks object bounding boxes and is only a warning; it does not merge or rewrite imported toolpaths.

The editor is designed around a `225 x 225 x 265 mm` Neptune 4 Pro build volume. Always review generated G-code before sending it to a printer.

## Controls

| Control | Action |
| --- | --- |
| Left mouse drag | Orbit or move the selected object |
| Right mouse drag / Shift + drag | Pan the view |
| Mouse wheel | Zoom |
| Arrow keys | Move, scale, or rotate in the active tool mode |
| `Q` / `E` | Move the selected object down/up |
| `Esc` | Clear the selected object |

## Example Files

The [`examples`](examples/) directory contains several sample G-code files:

- `Scp-500.gcode`
- `Test.gcode`
- `scp-O5-keycard.gcode`
- `tool_holder.gcode`

## Sample Presets

The editor includes two built-in presets:

- **Multi-Color Cube**
- **Spiral Tower**

Choose a preset from the G-CODE panel, edit it if needed, and select **Render**.

## Browser Requirements

Use a current desktop browser with WebGL enabled. An internet connection may be required to load the Three.js library used by the application.

## Safety

This is an editing and preview tool, not a slicer or G-code validator. Generated files are not guaranteed to be compatible with every printer or printer firmware. The app cannot safely fuse arbitrary imported G-code paths into merged geometry. Inspect the toolpaths and test output carefully before printing.
