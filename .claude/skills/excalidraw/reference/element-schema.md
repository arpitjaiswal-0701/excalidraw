# Excalidraw element schema reference

Source of truth in this repo: `packages/element/src/types.ts` and the test
fixtures in `packages/excalidraw/tests/fixtures/`. The scene file `version` is
`2` (`VERSIONS.excalidraw` in `packages/common/src/constants.ts`).

## Required base fields (every element)

Every element — whatever its `type` — must include all of these. Omitting them
can cause the scene to fail to load or render oddly.

| Field | Type | Notes / typical value |
|-------|------|----------------------|
| `id` | string | unique, e.g. a 21-char nanoid-like string |
| `type` | string | `rectangle` \| `ellipse` \| `diamond` \| `text` \| `arrow` \| `line` \| `frame` \| `image` \| ... |
| `x`, `y` | number | top-left position in scene space |
| `width`, `height` | number | bounding box size |
| `angle` | number | rotation in radians; `0` for none |
| `strokeColor` | string | hex, e.g. `"#1e1e1e"` |
| `backgroundColor` | string | hex or `"transparent"` |
| `fillStyle` | string | `"solid"` \| `"hachure"` \| `"cross-hatch"` \| `"zigzag"` |
| `strokeWidth` | number | `1` (thin), `2` (bold), `4` (extra bold) |
| `strokeStyle` | string | `"solid"` \| `"dashed"` \| `"dotted"` |
| `roughness` | number | `0` architect, `1` artist, `2` cartoonist |
| `opacity` | number | `0`–`100` |
| `roundness` | object\|null | `{ "type": 3 }` for rounded rectangles, else `null` |
| `seed` | number | random positive int (seeds rough.js shape) |
| `version` | number | start at `1` (incremented on edits) |
| `versionNonce` | number | random positive int |
| `index` | string\|null | fractional index; `null` is fine for generated files |
| `isDeleted` | boolean | `false` |
| `groupIds` | array | `[]` unless grouping |
| `frameId` | string\|null | `null` unless inside a frame |
| `boundElements` | array\|null | `[{ "id": "...", "type": "text"\|"arrow" }]` or `null` |
| `updated` | number | epoch ms, e.g. `Date.now()`; `1` is acceptable |
| `link` | string\|null | `null` |
| `locked` | boolean | `false` |

`roundness.type` values: `1` = legacy proportional, `2` = proportional radius,
`3` = adaptive (the common default for rounded rectangles).

## Generic shapes (rectangle / ellipse / diamond)

Just the base fields with the matching `type`. Example:

```json
{
  "id": "box-a-0001",
  "type": "rectangle",
  "x": 100, "y": 100, "width": 180, "height": 80,
  "angle": 0,
  "strokeColor": "#1e1e1e", "backgroundColor": "#a5d8ff",
  "fillStyle": "solid", "strokeWidth": 2, "strokeStyle": "solid",
  "roughness": 1, "opacity": 100, "roundness": { "type": 3 },
  "seed": 1041657908, "version": 1, "versionNonce": 1188004276,
  "index": null, "isDeleted": false, "groupIds": [], "frameId": null,
  "boundElements": [{ "id": "label-a-0001", "type": "text" }],
  "updated": 1, "link": null, "locked": false
}
```

## Text element

Adds these fields on top of the base:

| Field | Type | Notes |
|-------|------|-------|
| `text` | string | the visible text |
| `originalText` | string | same as `text` (pre-wrap source) |
| `fontSize` | number | `16` S, `20` M, `28` L, `36` XL |
| `fontFamily` | number | `5` = Excalifont (hand-drawn, default), `6` = Nunito (normal), `8` = Comic Shanns (code) |
| `textAlign` | string | `"left"` \| `"center"` \| `"right"` |
| `verticalAlign` | string | `"top"` \| `"middle"` \| `"bottom"` |
| `containerId` | string\|null | id of the shape this label sits inside, or `null` for free text |
| `lineHeight` | number | `1.25` |
| `autoResize` | boolean | `true` for free text; `false` when bound to a container |

For a label centered inside a box: set `containerId` to the box id, use
`textAlign: "center"`, `verticalAlign: "middle"`, and add this text element's id
to the box's `boundElements`. Position `x`/`y` roughly at the box center; the
editor recomputes it on load.

```json
{
  "id": "label-a-0001",
  "type": "text",
  "x": 130, "y": 128, "width": 120, "height": 25, "angle": 0,
  "strokeColor": "#1e1e1e", "backgroundColor": "transparent",
  "fillStyle": "solid", "strokeWidth": 2, "strokeStyle": "solid",
  "roughness": 1, "opacity": 100, "roundness": null,
  "seed": 12345, "version": 1, "versionNonce": 67890,
  "index": null, "isDeleted": false, "groupIds": [], "frameId": null,
  "boundElements": null, "updated": 1, "link": null, "locked": false,
  "text": "Start", "originalText": "Start",
  "fontSize": 20, "fontFamily": 5,
  "textAlign": "center", "verticalAlign": "middle",
  "containerId": "box-a-0001", "lineHeight": 1.25, "autoResize": false
}
```

## Arrow / line element

Adds these fields on top of the base:

| Field | Type | Notes |
|-------|------|-------|
| `points` | array of `[x, y]` | relative to the element's `x`/`y`; first is usually `[0, 0]` |
| `startBinding` | object\|null | `{ "elementId": "...", "focus": 0, "gap": 4 }` |
| `endBinding` | object\|null | same shape as `startBinding` |
| `startArrowhead` | string\|null | usually `null` |
| `endArrowhead` | string\|null | `"arrow"` for a normal arrow; `null` for a plain line |

`width`/`height` should equal the bounding box of `points`. The simplest valid
binding object is `{ "elementId": "<node-id>", "focus": 0, "gap": 4 }` (the
editor refines `focus`/`gap` on load). Remember to add the arrow's id to the
`boundElements` of both the start and end nodes.

```json
{
  "id": "edge-ab-0001",
  "type": "arrow",
  "x": 280, "y": 140, "width": 120, "height": 0, "angle": 0,
  "strokeColor": "#1e1e1e", "backgroundColor": "transparent",
  "fillStyle": "solid", "strokeWidth": 2, "strokeStyle": "solid",
  "roughness": 1, "opacity": 100, "roundness": { "type": 2 },
  "seed": 55555, "version": 1, "versionNonce": 99999,
  "index": null, "isDeleted": false, "groupIds": [], "frameId": null,
  "boundElements": null, "updated": 1, "link": null, "locked": false,
  "points": [[0, 0], [120, 0]],
  "startBinding": { "elementId": "box-a-0001", "focus": 0, "gap": 4 },
  "endBinding":   { "elementId": "box-b-0001", "focus": 0, "gap": 4 },
  "startArrowhead": null, "endArrowhead": "arrow"
}
```

Other arrowheads: `"triangle"`, `"bar"`, `"circle"`, `"diamond"` (and their
`*_outline` variants).

## Suggested color palette (matches Excalidraw defaults)

- Stroke: `#1e1e1e` (default), `#e03131` red, `#2f9e44` green, `#1971c2` blue, `#f08c00` orange
- Background fills: `#a5d8ff` blue, `#b2f2bb` green, `#ffc9c9` red, `#ffec99` yellow, `transparent`

## Complete minimal scene (two boxes + arrow)

```json
{
  "type": "excalidraw",
  "version": 2,
  "source": "https://excalidraw.com",
  "elements": [
    {
      "id": "box-a-0001", "type": "rectangle",
      "x": 100, "y": 100, "width": 180, "height": 80, "angle": 0,
      "strokeColor": "#1e1e1e", "backgroundColor": "#a5d8ff",
      "fillStyle": "solid", "strokeWidth": 2, "strokeStyle": "solid",
      "roughness": 1, "opacity": 100, "roundness": { "type": 3 },
      "seed": 11111, "version": 1, "versionNonce": 22222,
      "index": null, "isDeleted": false, "groupIds": [], "frameId": null,
      "boundElements": [
        { "id": "label-a", "type": "text" },
        { "id": "edge-ab", "type": "arrow" }
      ],
      "updated": 1, "link": null, "locked": false
    },
    {
      "id": "label-a", "type": "text",
      "x": 150, "y": 128, "width": 80, "height": 25, "angle": 0,
      "strokeColor": "#1e1e1e", "backgroundColor": "transparent",
      "fillStyle": "solid", "strokeWidth": 2, "strokeStyle": "solid",
      "roughness": 1, "opacity": 100, "roundness": null,
      "seed": 33333, "version": 1, "versionNonce": 44444,
      "index": null, "isDeleted": false, "groupIds": [], "frameId": null,
      "boundElements": null, "updated": 1, "link": null, "locked": false,
      "text": "Input", "originalText": "Input", "fontSize": 20, "fontFamily": 5,
      "textAlign": "center", "verticalAlign": "middle",
      "containerId": "box-a-0001", "lineHeight": 1.25, "autoResize": false
    },
    {
      "id": "box-b-0001", "type": "rectangle",
      "x": 400, "y": 100, "width": 180, "height": 80, "angle": 0,
      "strokeColor": "#1e1e1e", "backgroundColor": "#b2f2bb",
      "fillStyle": "solid", "strokeWidth": 2, "strokeStyle": "solid",
      "roughness": 1, "opacity": 100, "roundness": { "type": 3 },
      "seed": 55555, "version": 1, "versionNonce": 66666,
      "index": null, "isDeleted": false, "groupIds": [], "frameId": null,
      "boundElements": [
        { "id": "label-b", "type": "text" },
        { "id": "edge-ab", "type": "arrow" }
      ],
      "updated": 1, "link": null, "locked": false
    },
    {
      "id": "label-b", "type": "text",
      "x": 450, "y": 128, "width": 80, "height": 25, "angle": 0,
      "strokeColor": "#1e1e1e", "backgroundColor": "transparent",
      "fillStyle": "solid", "strokeWidth": 2, "strokeStyle": "solid",
      "roughness": 1, "opacity": 100, "roundness": null,
      "seed": 77777, "version": 1, "versionNonce": 88888,
      "index": null, "isDeleted": false, "groupIds": [], "frameId": null,
      "boundElements": null, "updated": 1, "link": null, "locked": false,
      "text": "Output", "originalText": "Output", "fontSize": 20, "fontFamily": 5,
      "textAlign": "center", "verticalAlign": "middle",
      "containerId": "box-b-0001", "lineHeight": 1.25, "autoResize": false
    },
    {
      "id": "edge-ab", "type": "arrow",
      "x": 280, "y": 140, "width": 120, "height": 0, "angle": 0,
      "strokeColor": "#1e1e1e", "backgroundColor": "transparent",
      "fillStyle": "solid", "strokeWidth": 2, "strokeStyle": "solid",
      "roughness": 1, "opacity": 100, "roundness": { "type": 2 },
      "seed": 99999, "version": 1, "versionNonce": 10101,
      "index": null, "isDeleted": false, "groupIds": [], "frameId": null,
      "boundElements": null, "updated": 1, "link": null, "locked": false,
      "points": [[0, 0], [120, 0]],
      "startBinding": { "elementId": "box-a-0001", "focus": 0, "gap": 4 },
      "endBinding": { "elementId": "box-b-0001", "focus": 0, "gap": 4 },
      "startArrowhead": null, "endArrowhead": "arrow"
    }
  ],
  "appState": { "viewBackgroundColor": "#ffffff", "gridModeEnabled": false },
  "files": {}
}
```
