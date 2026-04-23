# figma-create-design-system-rules — 设计系统规则生成 Skill

## 基本信息

| 字段 | 值 |
|------|-----|
| 来源 URL | https://github.com/figma/mcp-server-guide/tree/main/skills/figma-create-design-system-rules |
| 原始 Skill 名称 | `figma-create-design-system-rules` |
| 下载日期 | 2026-04-20 |
| 类型 | 官方 Skill |
| 本地目录映射 | `design-system-audit/`（最接近 design system audit 的官方 Skill） |

## 用途说明

为项目生成定制化的设计系统规则，指导 AI 编码 Agent（Claude Code、Cursor、Codex CLI）在实现 Figma 设计时遵循团队约定。

涵盖内容：
- 分析代码库现有组件组织方式
- 生成组件规则、样式规则、Figma MCP 集成规则
- 将规则写入 `CLAUDE.md` / `AGENTS.md` / `.cursor/rules/`
- 包含 React+Tailwind、Vue+CSS 等完整示例

## 安装方式

```bash
mkdir -p ~/.claude/skills/figma-create-design-system-rules
cp SKILL.md ~/.claude/skills/figma-create-design-system-rules/SKILL.md
```

安装后调用：

```
/figma-create-design-system-rules
```

## 与自研 design-system-audit Skill 的关系

官方此 Skill 侧重于**生成**设计系统规则文档，而自研的 `design-system-audit` Skill 侧重于对已有 Figma 文件进行**合规检查**。两者功能互补，建议配合使用。
