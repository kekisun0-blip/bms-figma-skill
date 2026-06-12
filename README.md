# bms-figma · Cursor Agent Skill

将 [BMS Figma 设计文件](https://www.figma.com/design/PYpYS3Ojupjhksz2CkvU2i/BMS?node-id=0-1)（Business Module System · Vitamin Play 设计系统）落地为前端代码的 Cursor Skill 包。

## 安装

```bash
git clone https://github.com/kekisun0-blip/bms-figma-skill.git
```

**项目级**（随项目共享）：

```bash
mkdir -p .cursor/skills/bms-figma
cp -r bms-figma-skill/* .cursor/skills/bms-figma/
```

**个人级**（所有项目可用）：

```bash
mkdir -p ~/.cursor/skills/bms-figma
cp -r bms-figma-skill/* ~/.cursor/skills/bms-figma/
```

重启 Cursor 或新开 Agent 对话后生效。

## 文件结构

| 文件 | 说明 |
|------|------|
| `SKILL.md` | Agent 主入口 |
| `design-tokens.md` | 颜色 / 字体 / 间距（已同步 Figma） |
| `components.md` | 组件映射与 HTML 模板 |
| `figma-source.md` | Figma 结构、nodeId、MCP 命令 |
| `examples.md` | 实现示例与反模式 |

## 使用

在 Cursor Agent 中说：

- 「按 bms-figma skill 实现 xxx 页面」
- 「从 BMS Figma 同步 design tokens」

## 设计源

| 字段 | 值 |
|------|-----|
| fileKey | `PYpYS3Ojupjhksz2CkvU2i` |
| Token 同步 nodeId | `5:84250` |
| 设计系统 | Vitamin Play (vp/) · Inter |

## 前置条件

- Figma MCP 已连接（`/add-plugin figma`）
- BMS 文件已分享给 MCP 账号
- Full/Dev 席位可频繁调用 MCP
