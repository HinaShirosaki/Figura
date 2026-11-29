# Figura

A [Hikari](https://github.com/HinaShirosaki/Hikari) plugin for editable scientific
figures and data plots. Describe a figure, Codex draws it on a canvas, and every
piece — SVG artwork, raster images, Plotly plots and text labels — stays a
separate layer you and Codex can keep editing.

Figura runs inside Hikari; it is not a standalone app. This repository is the
whole plugin: no npm install, no build step, no imports from Hikari's source.
Controls, agent tools and storage are covered in full in
[USER_GUIDE.md](USER_GUIDE.md).

## Install

1. In Hikari, open **Settings → Plugins**, paste
   `https://github.com/HinaShirosaki/Figura` and choose **Install from GitHub**.
2. Review its host access, turn it on, click **Reload App**, and configure
   Hikari storage.
3. Open **More → Figura** and sign in to Codex.

To install from a local copy instead, clone it into a folder named
`scientific-illustration` (the installer checks that the folder name matches the
manifest id) and use **Add Plugin Folder**:

```bash
git clone https://github.com/HinaShirosaki/Figura.git scientific-illustration
```

Saved figures live in Hikari storage, not in the plugin folder, so removing or
re-adding the plugin keeps them. An install made before the `layout` permission
existed must be re-added to grant it.

## Start a figure

- **From a description:** type it into the composer under an empty canvas and
  click **Draw with Codex** (⌘Enter), or send it from the chat rail. Later
  changes go through the chat rail.
- **From a protocol:** **Protocol → … → Generate illustration**.
- **From a paper:** select PDF text and choose **Generate illustration** in the
  hover toolbar.

The protocol and paper actions open a new figure and save their source (the
protocol, or the passage, page and paper Markdown) with it, so Codex can use it in
later edits. Hikari passes only the item you clicked; Figura needs no general
protocol or paper read permission.

Each figure has its own chat and Codex session. Switching figures restores that
conversation and its unsent draft.

## Editing

- **Layers:** vector, raster, plot and text layers with previews, visibility and
  property controls. Double-click a label to edit its text on the canvas. Drag
  rows, or press Alt+↑/↓, to reorder layers; groups move as one.
- **Select & move (V)** and **Freehand select (L):** drag empty space to select,
  drag a selection to move it, use the eight handles to resize (hold Shift to keep
  the proportions; text keeps its font size). Shift-click adds to the selection;
  Alt picks one member of a group. Clicks pass through transparent pixels to the
  layer underneath.
- **Rotate** with the round handle; hold Shift to snap to 15°.
- **Group / Ungroup** (⌘G / ⌘⇧G) and **Align and distribute** from the right
  toolbar.
- **Copy and paste** (⌘C / ⌘V) between figures; copies keep formatting, rotation
  and grouping.
- **Right-click** (or Shift+F10) for Copy, Paste, Group, Ungroup,
  **Save as an asset…** and, on the canvas, **Generate here with Codex…**, which
  adds one new component centered where you clicked.
- **Assets**, beside **Illustrations** in the left rail's switch, keeps reusable
  components shared by all figures in a thumbnail grid. Hover or focus a thumbnail
  to see its larger preview and description under the grid; click it to insert a copy. Save a selection,
  use **Import asset…** or **Import folder…** for SVG, PNG, JPEG or WebP files, or use
  **Generate asset…** to have Codex make one (SVG or image generation, per the
  figure's Image generation settings, in the figure's image style or one chosen
  for that asset) without touching the canvas.
- **Drag images in:** drop SVG, PNG, JPEG or WebP files on the canvas to add them
  as layers.
- **Colors** in Layers recolor an SVG layer one color at a time; the active swatch
  highlights where its color is used.
- **Figure palette** (palette icon in the toolbar) holds up to 8 main colors;
  add one by its hex code or pick it.
  Codex draws new artwork with them, and color pickers offer them.
- **Crop selected image** crops a raster layer in place; the saved asset is left
  untouched.
- **Canvas size** presets or **Custom…** dimensions; zoom and **Fit** change only
  the view.
- **Undo / Redo** use Hikari's system buttons, ⌘Z, and ⌘⇧Z or Ctrl+Y, for the
  last 25 edits of the open figure.
- **Export** as SVG, PNG or PowerPoint. The `.pptx` has one slide with each layer
  as its own object and labels as editable text boxes.

On Windows use Ctrl in place of ⌘.

## How Codex draws

- **Artwork first:** illustration requests depict recognizable subjects and
  actions with reusable assets, SVG or generated components, then add concise
  editable labels. The final review checks that prose and generic labeled boxes
  have not replaced the requested visuals. Text-only requests and label edits
  keep their requested scope.
- **Detail** (Simple, Standard, Detailed) sets how much scientific detail the
  brief asks for. It is saved per figure and does not redraw existing artwork.
- **Renderer per component:** SVG for arrows, panels and exact geometry,
  Plotly for data, and editable text for labels. Codex chooses SVG or its
  built-in `image_gen` for illustrative subjects using the saved target.
- **Image generation settings** (beside Detail): off means SVG first; on sets a
  target share of 0–100% of eligible artwork by placed area. At 100%, flat and
  stylized subjects qualify whenever they can be placed as separate images
  without sacrificing precision or editability. **Image style** and **Style
  notes** steer new generated images only.
- **Automatic** prefers SVG when it depicts the subject clearly, and can choose
  image generation directly when the required appearance calls for it; it does
  not require a failed SVG draft first.
- **Image generation** uses the signed-in Codex; there is no separate provider or
  API key. Hikari imports results from Codex's own `generated_images` folder and
  stores the bytes in the figure. If generation is unavailable, Codex says so and
  falls back to SVG.
- **Plots** are rendered by Hikari's bundled Plotly.js through `plotly.render`.
  Each plot keeps its data, layout and processing notes so Codex can revise it.
- **Assets first:** before each drawing or edit, Codex checks the asset library
  descriptions, reads editable sources, previews candidates as native images,
  and reuses suitable components. Add descriptions when saving, or edit them with
  each asset's info button; search matches names and descriptions.
  Generated images and finished multi-layer groups
  are saved there automatically.
- **Visual review:** a run that edited the canvas completes only after Codex
  renders the latest canvas and records what it checked with `inspect`. Hikari
  prompts once if the step is skipped; artwork already saved is kept either way.

Codex reaches the canvas through Hikari's `plugin_canvas` MCP tool. The drawing
instructions and request schema live in
[agent/figure-agent.mjs](agent/figure-agent.mjs); both are
returned on every canvas read. See **Agent tools** in the user guide for the
action reference.

## Storage and limits

Figures are saved under `Plugins/Figura/` in the Hikari storage root:
`library.json` indexes them, each figure alternates between two scene files, and
reusable assets sit beside them. Older single-figure `workspace.json` files and
scratch canvases migrate automatically.

| Limit | Value |
| --- | --- |
| Figures in the library | 100 |
| Layers per figure | 500 |
| Saved figure size | 12 million characters |
| Raster image | PNG, JPEG or WebP, 5 MiB, 64 megapixels |

## Permissions

| Permission | Used for |
| --- | --- |
| `storage`, `files` | The figure and asset library |
| `downloads` | Export through a save dialog |
| `agent:chat` | Sending your prompt to the figure's chat |
| `agent:canvas` | Letting Codex read, edit and render the canvas |
| `clipboard:read` | Pasting chemical structure previews from ChemDraw using Sample's native clipboard reader |
| `layout` | Remembering the left rail's width and folded state |

## Development

[index.html](index.html) loads [main.mjs](main.mjs), which connects the workspace
to the canvas, layer inspector, and host. [canvas-view.mjs](canvas-view.mjs)
renders the canvas, and [canvas-gestures.mjs](canvas-gestures.mjs) handles pointer
editing. [model.mjs](model.mjs) validates figure data and edit operations.
[workspace.mjs](workspace.mjs) serializes changes to the [illustration library](library.mjs)
and [reusable assets](reusable-assets.mjs). [figure-export.mjs](figure-export.mjs)
handles SVG, PNG, and PowerPoint exports.

`vendor/` bundles Cropper.js 1.6.2,
PptxGenJS 4.0.1 (both MIT) and the Inter font, so everything works offline.
[icon.svg](icon.svg) is the dock icon; Hikari tints it to the current theme.

The unit tests need Node.js 22 or newer and no dependencies. GitHub Actions runs
them on every push and pull request.

```bash
npm test
```

## License

Apache-2.0; see [LICENSE](LICENSE). Bundled libraries and fonts are listed in
[THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).
