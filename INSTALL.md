# 安装指南（INSTALL.md）

> 本指南说明如何安装和使用这个工具包中的所有 Skills 和模板。
> 预计安装时间：10-15 分钟

---

## 前提条件

在开始之前，确认以下条件已满足：

- [ ] 已安装 Claude Code CLI
- [ ] 已配置 Figma MCP（能在 Claude Code 里调用 Figma 操作）
- [ ] 有 Figma 账号和设计文件

---

## 安装顺序

**重要**：必须按以下顺序安装，官方基础 Skill 要最先装。

```
Step 1: 安装官方 foundation Skill（必须最先）
Step 2: 安装其他官方 Skills
Step 3: 安装社区 Skills
Step 4: 安装自研 Skills（顺序无关）
Step 5: 验证安装
```

---

## Step 1：安装官方 Foundation Skill（必须最先）

Foundation Skill（figma-use）是所有 Figma MCP 操作的基础，其他 Skill 依赖它。

```bash
# 确认 Claude Code Skills 目录存在（如果不存在会自动创建）
mkdir -p ~/.claude/skills

# 复制 foundation skill
cp -r ~/Desktop/figma-mcp-skills/official-skills/foundation ~/.claude/skills/figma-use
```

验证：
```bash
ls ~/.claude/skills/figma-use
# 应该看到：SKILL.md  README.md
```

---

## Step 2：安装其他官方 Skills

```bash
# 安装生成设计 Skill
cp -r ~/Desktop/figma-mcp-skills/official-skills/generate-design ~/.claude/skills/figma-generate-design

# 安装设计系统规则 Skill
cp -r ~/Desktop/figma-mcp-skills/official-skills/design-system-audit ~/.claude/skills/figma-create-design-system-rules

# 安装实现设计 Skill
cp -r ~/Desktop/figma-mcp-skills/official-skills/fix-design-issues ~/.claude/skills/figma-implement-design
```

---

## Step 3：安装社区 Skills

```bash
# 安装 Design System 合规审计 Skill
cp -r ~/Desktop/figma-mcp-skills/community-skills/ds-compliance-audit ~/.claude/skills/ds-compliance-audit
```

---

## Step 4：安装自研 Skills

```bash
# 安装所有 5 个自研 Skill
cp -r ~/Desktop/figma-mcp-skills/custom-skills/design-md-generator ~/.claude/skills/design-md-generator
cp -r ~/Desktop/figma-mcp-skills/custom-skills/design-audit-fix-loop ~/.claude/skills/design-audit-fix-loop
cp -r ~/Desktop/figma-mcp-skills/custom-skills/handoff-note ~/.claude/skills/handoff-note
cp -r ~/Desktop/figma-mcp-skills/custom-skills/multi-screen-stepwise ~/.claude/skills/multi-screen-stepwise
cp -r ~/Desktop/figma-mcp-skills/custom-skills/visual-disambiguation ~/.claude/skills/visual-disambiguation
```

一键安装所有自研 Skill：
```bash
for skill in design-md-generator design-audit-fix-loop handoff-note multi-screen-stepwise visual-disambiguation; do
    cp -r ~/Desktop/figma-mcp-skills/custom-skills/$skill ~/.claude/skills/$skill
    echo "✅ 已安装 $skill"
done
```

---

## Step 5：验证安装

```bash
# 列出所有已安装的 Skills
ls ~/.claude/skills/

# 预期看到：
# design-md-generator
# design-audit-fix-loop
# handoff-note
# multi-screen-stepwise
# visual-disambiguation
# figma-use
# figma-generate-design
# figma-create-design-system-rules
# figma-implement-design
# ds-compliance-audit
```

---

## 如何使用场景化模板

模板不需要"安装"，是直接使用的话术文件。

**使用方法**：
1. 打开对应的 `.md` 文件（在 `templates/` 目录下）
2. 找到"基础话术框架"部分
3. 复制框架文本，填入你的具体信息
4. 直接发给 Claude（在 Claude Code 或 claude.ai 里均可）

**三个模板适用场景快速参考**：
- 要批量生成组件文档 → `component-doc-batch-generation.md`
- 要验证复杂交互逻辑 → `complex-interaction-real-prototype.md`
- 要设计 AI 产品界面 → `ai-product-interface-design.md`

---

## 在项目里使用 design.md

`design-md-generator` Skill 会生成一个 `design.md` 文件。

**放置位置**：放在你的设计项目根目录下，命名为 `design.md`。

```
your-project/
├── design.md          ← 放在这里
├── assets/
├── components/
└── ...
```

当你在项目目录里启动 Claude Code 会话时，Claude 会自动读取 `design.md` 作为设计规范基准。

---

## 卸载

如果需要移除某个 Skill：

```bash
rm -rf ~/.claude/skills/[skill-name]

# 例如：
rm -rf ~/.claude/skills/design-md-generator
```

---

## 更新 Skills

当本工具包更新时，重新运行安装命令即可覆盖旧版本：

```bash
cp -r ~/Desktop/figma-mcp-skills/custom-skills/design-audit-fix-loop ~/.claude/skills/design-audit-fix-loop
```

---

## 常见问题

**Q：Skill 安装后在 Claude Code 里看不到？**
重启 Claude Code 会话（`/exit` 然后重新打开），Skills 在新会话里加载。

**Q：调用 Skill 时 Claude 说"找不到这个 Skill"？**
确认 Skill 目录里有 `SKILL.md` 文件（不是其他名称），且文件有 front matter（开头的 `---` 包裹的部分）。

**Q：design-audit-fix-loop 提示找不到 design.md？**
先运行 `design-md-generator` Skill 生成 design.md，然后将文件放到项目根目录。

**Q：handoff-note 往 Figma 写入失败？**
检查 Figma MCP 是否有写入权限（需要"Editor"权限，"Viewer"权限无法写入）。Skill 会在写入失败时降级输出纯文本版。

**Q：官方 Skills 文件内容显示为英文，可以用吗？**
可以，Claude 会自动理解内容。这些 Skill 文件是给 Claude 读的"行为规范"，不是给你读的文档。

---

*安装遇到问题？查看各 Skill 目录下的 README.md 获取详细说明。*
