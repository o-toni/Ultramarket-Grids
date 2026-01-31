# Ultramarket Grids — Plugin Guide

Generate structured, colorized grids within a selected rectangle, frame, or group. The plugin creates a grid frame aligned to your selection, optionally masked to fit partial cells, and supports density-based visibility with transparent “empty” cells.

## Quick Start
1. Select a rectangle, frame, or group on the canvas.
2. Open the plugin.
3. Set the cell size and other options in the UI.
4. Click Generate.

## What It Creates
- A new frame positioned over your selection.
- A grid of square cells inside that frame.
- If your selection dimensions are not divisible by the cell size, the frame clips content so the grid fits cleanly.
- Empty spaces are filled with 0‑opacity cells so the grid stays complete.

## Inputs and Behaviors

### Selection
Supported types:
- Rectangle
- Frame
- Group

If nothing valid is selected, the plugin will show an error.

### Cell Size
Sets the size (in px) of each square cell. The grid dimensions are calculated from the selection size:
- Columns = selection width ÷ cell size (rounded up)
- Rows = selection height ÷ cell size (rounded up)

### Opacity Density
Controls how many cells are visible.
- 100%: all cells are fully visible.
- Below 100%: some cells become 0‑opacity while still being created.

### Colors
If you provide a color list, each visible cell uses a randomly chosen color from that list. If no colors are provided, a neutral light gray is used.

## Output Naming
The generated frame is named:

Grid (<cellSize>px - <cols>x<rows>)

Example: Grid (20px - 12x8)

## Limits and Safeguards
- Maximum selection size: 2500 × 2500 px
- Maximum grid size: 250 × 250 cells

These limits prevent heavy documents and performance issues.

## Regenerating
Generating a new grid removes the previously created grid frame from the last run, keeping the canvas clean.

## Tips
- Use larger cell sizes for very large shapes.
- Use opacity density < 100% to create a randomized grid texture while retaining full grid structure.
- If you need perfect alignment to the selection bounds, choose a cell size that divides the selection dimensions evenly.

## Troubleshooting
- “Please select a rectangle, frame, or group” → select a valid shape and try again.
- “Grid is too large” → increase cell size.
- “Shape is too large” → reduce the selected shape size.
