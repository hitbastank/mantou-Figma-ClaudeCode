# figma-generate-design — 生成设计稿 Skill

## 基本信息

| 字段 | 值 |
|------|-----|
| 来源 URL | https://github.com/figma/mcp-server-guide/tree/main/skills/figma-generate-design |
| 原始 Skill 名称 | `figma-generate-design` |
| 下载日期 | 2026-04-20 |
| 类型 | 官方 Skill |

## 用途说明

将应用页面、视图或多区块布局转换为 Figma 设计稿。配合 `figma-use` Skill 一起使用。

涵盖内容：
- 从代码构建完整页面屏幕的工作流
- 设计系统组件发现（`search_design_system`）
- 变量、样式发现与绑定
- 增量分区块构建流程
- 与 `generate_figma_design` 并行工作流（含图片处理）

## 安装方式

将 `SKILL.md` 复制到 Claude Code 的 Skills 目录：

```bash
mkdir -p ~/.claude/skills/figma-generate-design
cp SKILL.md ~/.claude/skills/figma-generate-design/SKILL.md
```

安装后调用：

```
/figma-generate-design
```

## 依赖

使用此 Skill 前必须先加载 `figma-use`（foundation 目录下的 Skill）。
