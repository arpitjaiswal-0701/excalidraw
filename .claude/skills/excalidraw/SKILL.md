---
name: Excalidraw Diagram Generator
description: Generate valid .excalidraw scene files (Excalidraw JSON) from a textual description — boxes, arrows, text, flowcharts, diagrams. Use when the user asks to create, draw, sketch, or generate an Excalidraw diagram, a .excalidraw file, or an architecture/flow diagram that should open in Excalidraw.
argument-hint: [description of the diagram to draw]
---

## Goal

Produce a `.excalidraw` file (Excalidraw scene JSON) that opens cleanly in
excalidraw.com or the embedded editor. The user describes a diagram in words;
you emit a complete, valid scene.

Arguments (if provided): `$ARGUMENTS` is the description of the diagram to draw.
If no description is given, ask the user what they want to draw.

## Output contract

Write the result to a file named after the diagram, e.g. `<name>.excalidraw`
(ask or infer a sensible name; default to `diagram.excalidraw` in the cwd).
The file is a single JSON object:

```json
{
  "type": "excalidraw",
  "version": 2,
  "source": "https://excalidraw.com",
  "elements": [ /* one object per shape, see reference */ ],
  "appState": { "viewBackgroundColor": "#ffffff", "gridModeEnabled": false },
  "files": {}
}
```

For the full element schema, every required field, default values, color
palette, and worked examples (a box with a label, an arrow bound between two
boxes, a 3-node flowchart), **read `reference/element-schema.md` in this skill
directory** before generating. Do not generate from memory — the binding and
required-field details matter for the file to load without errors.

## Procedure

1. If `$ARGUMENTS` is empty, ask what to draw. Otherwise parse it into a list
   of nodes (shapes + labels) and edges (arrows/lines between them).
2. Read `reference/element-schema.md` for the exact element shape.
3. Lay the scene out on a grid. Keep shapes from overlapping: pick `x`/`y`/
   `width`/`height` so boxes are spaced (e.g. 220px horizontal / 150px vertical
   pitch). Arrows connect edges of the nodes they link.
4. Give every element a unique `id` (short random string), a unique `seed`
   and `versionNonce` (random positive integers), and fill **all** required
   base fields — missing fields cause load errors.
5. For labels inside a shape: create a separate `text` element with
   `containerId` set to the shape's id, and add the text id to the shape's
   `boundElements`.
6. For arrows between shapes: set `startBinding`/`endBinding` to reference the
   node ids, and add the arrow id to each node's `boundElements`.
7. Write the JSON to the `.excalidraw` file with `Write`. Pretty-print it
   (2-space indent) so it's diff-friendly.
8. Validate the JSON parses (e.g. `node -e "JSON.parse(require('fs').readFileSync('<file>','utf8'))"`),
   then tell the user the path and that they can drag it into excalidraw.com or
   open it via the app's "Open" menu.

## Notes

- This produces the **scene file**, not a rendered PNG/SVG. Mention that the
  user opens it in Excalidraw to view/export.
- Coordinates are in scene space; the editor auto-fits on open, so absolute
  position doesn't matter, only relative layout.
- Keep it deterministic and minimal: only the fields in the reference, no
  invented properties.
