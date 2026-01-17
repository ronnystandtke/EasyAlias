# EasyAlias

FreeCAD macro that quickly creates safe, valid cell aliases from adjacent
cells in a Spreadsheet, with robust handling for column A and invalid labels.

## What it does
- Works on the currently selected Spreadsheet(s) (including linked sheets).
- For each selected cell, reads the **left** cell in the same row.
- Sanitizes that text into a valid alias (letters, digits, underscores).
- Sets the alias on the selected cell.
- Skips invalid or empty aliases and safely ignores column A.

## How to use
1. Open FreeCAD and select a Spreadsheet in the tree.
2. In the Spreadsheet, select the target cells to receive aliases.
3. Run the macro.

The macro will look at the cell immediately to the left of each selected cell
and turn its content into a safe alias for the selected cell.

## Alias rules
Input is cleaned with these rules:
- Trim spaces.
- Replace spaces and dots with underscores.
- Replace any other non-alphanumeric character with `_`.
- Collapse multiple underscores and trim leading/trailing `_`.
- Ensure it starts with a letter; if not, prefix with `a_`.
- Final alias must match: `[A-Za-z][A-Za-z0-9_]*`.

## Notes
- Column A is ignored because there is no left cell.
- Errors are shown in a dialog and do not stop processing other cells.
- The macro recomputes the active document after changes.

## Source
Original macro: https://wiki.freecadweb.org/Macro_EasyAlias
