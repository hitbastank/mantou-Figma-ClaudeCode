# figma-implement-design — 设计稿转代码 Skill

## 基本信息

| 字段 | 值 |
|------|-----|
| 来源 URL | https://github.com/figma/mcp-server-guide/tree/main/skills/figma-implement-design |
| 原始 Skill 名称 | `figma-implement-design` |
| 下载日期 | 2026-04-20 |
| 类型 | 官方 Skill |
| 本地目录映射 | `fix-design-issues/`（最接近 fix design issues 的官方 Skill） |

## 用途说明

将 Figma 设计稿转换为生产就绪的应用代码，实现像素级视觉还原。

涵盖内容：
- 从 Figma URL 解析 fileKey 和 nodeId
- 调用 `get_design_context` 获取设计结构数据
- 调用 `get_screenshot` 获取视觉参考
- 下载所需资源（图片、图标、SVG）
- 将 Figma 输出转换为项目约定的代码风格
- 7 步验证清单确保视觉还原度

## 安装方式

```bash
mkdir -p ~/.claude/skills/figma-implement-design
cp SKILL.md ~/.claude/skills/figma-implement-design/SKILL.md
```

安装后调用：

```
/figma-implement-design
```

## 与自研 fix-design-issues Skill 的关系

官方此 Skill 侧重于从头**实现** Figma 设计稿为代码，而自研的 `fix-design-issues` Skill 侧重于对已有代码实现进行**检查和修复**，使其与 Figma 设计对齐。两者场景互补。
