---
name: bms-figma
description: >-
  Implements BMS UI from the official Figma design file (PYpYS3Ojupjhksz2CkvU2i).
  Use when building BMS pages, panels, dashboards, syncing design tokens, or when
  the user shares the BMS Figma link or mentions BMS design specs.
---

# BMS Figma 设计实现

将 [BMS Figma 文件](https://www.figma.com/design/PYpYS3Ojupjhksz2CkvU2i/BMS?node-id=0-1) 落地为本项目（EMSLargeScreen）的前端代码。

## 设计源

| 字段 | 值 |
|------|-----|
| 文件名 | BMS |
| fileKey | `PYpYS3Ojupjhksz2CkvU2i` |
| 默认页面 nodeId | `0:1` |
| URL 格式 | `https://www.figma.com/design/PYpYS3Ojupjhksz2CkvU2i/BMS?node-id={id}` |

node-id 转换：`1-234` → `1:234`

## 技术栈（必须匹配项目）

- **HTML/CSS/JS** — 无框架，ES Module
- **Three.js** — 3D 地图 / 可视化（`third-party/three/`）
- **GSAP** — 入场与循环动画（`third-party/gsap/`）
- **ECharts 5** — 图表面板（CDN）
- **样式文件** — `styles.css`、`css/datav-panels.css`、`css/global-map.css`

不要引入 React/Vue/Tailwind；Figma MCP 返回的 React+Tailwind 代码仅作参考，必须改写为项目约定。

## 工作流程

### 1. 拉取设计（Figma MCP）

按优先级调用：

1. `get_metadata` — 获取页面/帧结构（fileKey=`PYpYS3Ojupjhksz2CkvU2i`，nodeId 省略则列页面）
2. `get_variable_defs` — 提取颜色/间距/字体变量
3. `get_design_context` — 获取目标帧的参考代码 + 截图 + 资源 URL
4. `get_screenshot` — 视觉验收对比（`maxDimension: 2048` 看细节）

对大型文件，逐帧调用 `get_design_context`，不要一次拉整页。

### 2. 适配到代码库

```
Figma 输出 → 提取 tokens → 映射 CSS 变量 → 写 HTML 结构 → 写 CSS → 接 JS 逻辑
```

**CSS 变量命名**：沿用 `--dv-*`（面板）和 `:root` 中的 `--accent-*`（导航/高亮）。新 token 写入 [design-tokens.md](design-tokens.md) 并同步到 `css/datav-panels.css` 或 `styles.css`。

**组件类名**：沿用现有前缀 — `.dv-panel`、`.dv-metric-*`、`.top-header`、`.sidebar`、`.nav-item`。

**面板边框**：使用 SVG `dv-panel-frame` 渐变描边（参考 `index.html` 中 `#stationPanel`）。

### 3. 实现检查清单

- [ ] 布局与 Figma 截图像素级对比（间距、字号、圆角）
- [ ] 深色背景 + 玻璃态面板（`backdrop-filter` + `--dv-glass-bg`）
- [ ] 渐变强调色一致（indigo → violet → sky）
- [ ] 数字用等宽/科技感字体（`JetBrains Mono` 或 `DIN`）
- [ ] 中文文案与 Figma 一致
- [ ] 动画用 GSAP，图表用 ECharts，不混用其他库
- [ ] 通过 HTTP 服务访问（`python3 -m http.server 8765`），非 file://

## 布局模式

BMS 大屏典型结构（与现有 `index.html` 对齐）：

```
.app
├── .top-header          # 52px 悬浮透明顶栏
├── .app-body
│   ├── .sidebar         # 110px 左侧导航
│   └── .main-content
│       ├── .map-section / 主视觉区
│       └── .bottom-panels  # 底部 dv-panel 组
```

详情见 [components.md](components.md)。

## 设计 Token

完整 token 表见 [design-tokens.md](design-tokens.md)（2026-06-12 已从 Figma 同步）。

BMS 文件基于 **Vitamin Play (Decathlon)** 设计系统，主色与 EMS 大屏不同：

| 语义 | BMS Figma | EMS 大屏映射 |
|------|-----------|--------------|
| Brand | `#3643ba` | `--dv-primary` 渐变体系 |
| 主文字 | `#101010` | `--dv-text` `#f0f4ff` |
| 次要文字 | `#616161` | `--dv-text-muted` |
| 边框 | `#e1e0df` | `--dv-border` |
| 字体 | Inter | 正文 Inter，数字 JetBrains Mono |

Token 同步首选 nodeId：`5:84250`（Specifications），不要用 `0:1`。

## Figma 访问故障排查

若 MCP 返回 "could not be accessed"：

1. 运行 `whoami` 确认登录账号
2. 确认 Figma 文件已分享给该账号（至少 View 权限）
3. View/Collab 席位每月仅 6 次 MCP 读取配额 — 需 Dev/Full 席位才能频繁同步
4. 确认 fileKey 正确，node-id 来自具体帧而非猜测

同步步骤详见 [figma-source.md](figma-source.md)。

## 附加资源

- [design-tokens.md](design-tokens.md) — 颜色、字体、间距 token
- [components.md](components.md) — 组件映射与 HTML 模板
- [figma-source.md](figma-source.md) — Figma 文件结构与同步记录
- [examples.md](examples.md) — 实现示例
