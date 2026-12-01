# fast-mermaid

Explore big Mermaid flowcharts one slice at a time.
One HTML file. No install, no build, nothing uploaded.

[简体中文](README.md) · English

![A large diagram sliced down to one subgraph](docs/layer.png)

## Why

Architecture diagrams grow until every line crosses every other line, and zooming does not help.
fast-mermaid uses the **subgraphs you already wrote**: pick one and you see only its nodes, plus the outside nodes they connect to (grey, labelled with the subgraph they live in). Click any node to see only its direct neighbors.

| Whole diagram | One subgraph | One node |
|---|---|---|
| ![](docs/whole.png) | ![](docs/layer.png) | ![](docs/focus.png) |

## Use it

- **Online**: open the GitHub Pages site of this repository.
- **Offline**: download the repository and double-click `index.html`.

Then drop a `.mmd`, `.mermaid` or `.md` file onto the page, paste Mermaid code, or click **Example**.

## Features

- **Slice by subgraph**, including nested ones. Edges into and out of the slice are kept.
- **Focus a node**: click it. `Esc` or **Back** returns.
- **Pan and zoom** with mouse, touchpad or keyboard, plus a minimap you can click or drag.
- **Live reload**: in Chrome or Edge, a file opened with **Open** or dropped in reloads every time you save it.
- **Markdown files** with several ```mermaid blocks: each block becomes its own diagram.
- **Download SVG** of the current view, slice included.
- **Private**: everything runs in your browser. The last opened diagrams are kept in local storage only.
- Chinese interface by default; switch to English with the button at the top right (remembered).

## Keys

| Key | Action |
|---|---|
| Scroll / pinch | Zoom (touchpad two-finger scroll pans) |
| Drag | Pan |
| Click a node | Show only its neighbors |
| `Esc` | Back |
| `0` | Fit the whole view |
| `1` | 100 % |
| `+`  `-` | Zoom in / out |

## How slicing works

The diagram is read with Mermaid's own parser. For the chosen subgraph (or node) a new flowchart is generated that contains its nodes, every edge touching them, and the nodes on the other end of those edges, grouped by the subgraph they belong to. `classDef`, `class` and `style` are carried over. Your file is never changed.

## Limitations

- Slicing works for `flowchart` / `graph`. Other diagram types are shown whole.
- `linkStyle` (index based) and `click` callbacks are not carried into slices.
- Live reload needs the File System Access API (Chrome, Edge). In Firefox and Safari, open the file again after saving.
- Slicing reads Mermaid's internal flowchart data. The bundled Mermaid is 12.3.0; after upgrading `vendor/mermaid.min.js`, run the example once to check.

## Similar projects

- [Drishyam](https://github.com/swas02/Drishyam): single-file pan and zoom viewer for SVG and Mermaid.
- [diagview](https://github.com/khadirullah/diagview): fullscreen viewer with zoom, search and minimap for embedding in sites.
- [obsidian-mermaid-inspector](https://github.com/Ixniyevonn/obsidian-mermaid-inspector): collapsible subgraphs inside Obsidian.

fast-mermaid focuses on one thing: turning one big flowchart into small, readable slices, outside any editor.

## License

MIT. Bundles [Mermaid](https://github.com/mermaid-js/mermaid) (MIT), see `vendor/LICENSE-mermaid.txt`.
