# AetherCAD — Browser-Based Floor Plan & Interior Designer

AetherCAD is an offline CAD-style floor-plan editor built using HTML, CSS, and vanilla JavaScript.

## Features

- Wall, room, door, window, rectangle, circle, line, text, and measurement tools
- Furniture library
- Selection and object movement
- Snap-to-grid
- Zoom and pan
- Mini-map
- Object properties
- Resize, rotate, duplicate, lock, recolor, and change opacity
- Layer creation, visibility, locking, and active-layer selection
- Undo and redo
- Copy and paste
- Keyboard shortcuts
- Project statistics
- Studio, 2BHK, office, and classroom templates
- LocalStorage auto-save
- PNG, SVG, and JSON export
- JSON import
- Feet, meters, and centimeters

## Folder Structure

```text
aethercad/
├── index.html
├── style.css
├── script.js
└── README.md
```

## Running

Extract the ZIP and open `index.html`.

No installation, package manager, server, or internet connection is required.

## Keyboard Shortcuts

- Ctrl/Cmd + S: Save
- Ctrl/Cmd + Z: Undo
- Ctrl/Cmd + Y: Redo
- Ctrl/Cmd + C: Copy
- Ctrl/Cmd + V: Paste
- Delete: Delete selected object
- Arrow keys: Move selected object

## Drawing Engine

AetherCAD uses the HTML Canvas API with a world coordinate system. The view stores an X offset, Y offset, and zoom scale. Drawing objects are stored as JSON records.

## Future Improvements

- Wall joins
- Smart doors and windows
- Multi-selection
- Resizing handles
- More material patterns
- More templates
- DXF import/export
- Multiple project library
- Printable dimension sheets
