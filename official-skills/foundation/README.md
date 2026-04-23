# figma-use — Foundation Skill

## 基本信息

| 字段 | 值 |
|------|-----|
| 来源 URL | https://github.com/figma/mcp-server-guide/tree/main/skills/figma-use |
| 原始 Skill 名称 | `figma-use` |
| 下载日期 | 2026-04-20 |
| 类型 | 官方 Skill |

## 用途说明

这是所有 Figma MCP 操作的**必须前置 Skill**。每次调用 `use_figma` 工具前，必须先加载此 Skill。

涵盖内容：
- Plugin API 关键规则（颜色范围、字体加载、页面切换等）
- 增量工作流程（分步骤操作，每步验证）
- 错误恢复机制
- Pre-Flight 检查清单（17 项）

## 安装方式

将 `SKILL.md` 复制到 Claude Code 的 Skills 目录：

```bash
# 创建目录（如不存在）
mkdir -p ~/.claude/skills/figma-use

# 复制文件
cp SKILL.md ~/.claude/skills/figma-use/SKILL.md
```

安装后，在 Claude Code 中通过以下方式调用：

```
/figma-use
```

## 注意事项

官方仓库在 `figma-use/references/` 下还有大量参考文档（API typings、gotchas、patterns 等），本次仅下载了主 `SKILL.md`。如需完整参考文档，请访问原始仓库手动下载。
