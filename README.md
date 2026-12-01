# fast-mermaid

把很大的 Mermaid 流程图拆成一块一块来看。
只有一个 HTML 文件：不用安装，不用构建，不上传任何内容。

简体中文 · [English](README.en.md)

![把一张大图拆到只剩一个分组](docs/layer.png)

## 为什么做这个

架构图越画越大，线条互相交叉，放大也看不清。
fast-mermaid 直接利用你图里**已经写好的 subgraph 分组**：选一个分组，就只显示这个分组里的节点，以及和它们直接相连的外部节点（灰色虚线框，标明属于哪个分组）。单击任意节点，就只看它的上下游。

| 整张图 | 一个分组 | 一个节点 |
|---|---|---|
| ![](docs/whole.png) | ![](docs/layer.png) | ![](docs/focus.png) |

## 怎么用

- **在线**：打开本仓库的 GitHub Pages 页面。
- **离线**：下载仓库，双击 `index.html`。

然后把 `.mmd`、`.mermaid` 或 `.md` 文件拖进页面，或者粘贴 Mermaid 代码，或者点 **看示例**。

## 功能

- **按分组拆开看**，支持嵌套分组，进出这个分组的连线都保留。
- **聚焦节点**：单击节点即可，按 `Esc` 或点 **返回** 回到上一个视图。
- **平移缩放**：鼠标、触控板、键盘都能用；右下角小地图可以点、可以拖。
- **实时刷新**：在 Chrome / Edge 里用 **打开** 或拖进来的文件，每次保存都会自动刷新。
- **Markdown 文件**里有多个 ```mermaid 代码块时，每块算一张图，可以切换。
- **下载 SVG**：下载当前视图，拆分后的视图也可以。
- **数据不出本机**：全部在浏览器里运行，上次打开的图只存在本机浏览器里。
- 界面默认中文，右上角按钮可切换英文，选择会被记住。

## 快捷操作

| 操作 | 作用 |
|---|---|
| 滚轮 / 双指捏合 | 缩放（触控板双指滑动是平移） |
| 拖动 | 平移 |
| 单击节点 | 只看它的上下游 |
| `Esc` | 返回 |
| `0` | 整个视图放进窗口 |
| `1` | 100% |
| `+`  `-` | 放大 / 缩小 |

## 拆分原理

用 Mermaid 自带的解析器读图，再为选中的分组（或节点）生成一张新的流程图：包含它的节点、所有连到这些节点的线，以及线另一头的节点，后者按所属分组归类。`classDef`、`class`、`style` 会一起带过去。原文件不会被修改。

## 限制

- 只有 `flowchart` / `graph` 能拆分，其他类型的图只能看整张。
- 按序号生效的 `linkStyle` 和 `click` 回调不会带进拆分视图。
- 实时刷新依赖浏览器的 File System Access API（Chrome、Edge）。Firefox 和 Safari 保存后需要重新打开文件。
- 拆分读取的是 Mermaid 内部的流程图数据。内置版本是 12.3.0，升级 `vendor/mermaid.min.js` 后先用示例跑一遍。

## 类似项目

- [Drishyam](https://github.com/swas02/Drishyam)：单文件的 SVG / Mermaid 平移缩放查看器。
- [diagview](https://github.com/khadirullah/diagview)：嵌入网站用的全屏查看器，带缩放、搜索和小地图。
- [obsidian-mermaid-inspector](https://github.com/Ixniyevonn/obsidian-mermaid-inspector)：Obsidian 里可折叠的 subgraph。

fast-mermaid 只专注一件事：脱离任何编辑器，把一张大流程图拆成能看清的小块。

## 许可证

MIT。内置的 [Mermaid](https://github.com/mermaid-js/mermaid) 也是 MIT 许可，见 `vendor/LICENSE-mermaid.txt`。
