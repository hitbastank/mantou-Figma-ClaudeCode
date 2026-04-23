# Figma MCP Skills 工具包

为 **Figma MCP + Claude Code** 工作流设计的完整 Skills 资产和场景化模板集合。

---

## 这个包包含什么？

```
figma-mcp-skills/
├── custom-skills/          # 5 个自研 Skill（最有价值，针对实际痛点）
├── official-skills/        # 4 个官方 Skill（来自 figma/mcp-server-guide）
├── community-skills/       # 1 个社区 Skill（ds-compliance-audit）
├── templates/              # 3 个场景化话术模板
├── README.md               # 本文件
└── INSTALL.md              # 安装指南
```

**5 分钟上手**：先看下方"核心流程"，再看 INSTALL.md。

---

## 核心流程（推荐入门顺序）

```
新设计项目启动
      ↓
[A1] design-md-generator → 生成项目 design.md
      ↓
用 Figma MCP 生成设计 / 或 [多屏任务 → A4 multi-screen-stepwise]
      ↓
[A2] design-audit-fix-loop → 审计 + 修复
      ↓
[A3] handoff-note → 自动生成交接便签
      ↓
如果视觉反复调不对 → [A5] visual-disambiguation → 切换 Figma 手动调整
```

---

## 自研 Skills 说明（custom-skills/）

### A1：design-md-generator

**解决的问题**：每次开新项目，设计规范都要重新告诉 Claude，效率极低。

**做什么**：通过对话式问卷收集颜色系统、字号阶梯、间距规则、圆角规范等信息，生成标准格式的 `design.md` 文件。后续所有任务（A2 审计、Figma 生成）都从这个文件读取规范。

**触发方式**：告诉 Claude "帮我生成 design.md" / "建立设计规范文档"

---

### A2：design-audit-fix-loop ⭐️ 最高价值

**解决的问题**：AI 生成的设计往往有裸写 hex、未绑文字样式、间距不规范等问题，手动检查费时。

**做什么**：三步循环——审计（生成偏差报告）→ 确认（用户选择修复哪些）→ 修复（逐条修复 + 二次验证）。审计基准从 design.md 读取。

**触发方式**：告诉 Claude "审计这一页" / "检查这个设计" / "修复设计偏差"

**前置条件**：项目需要有 design.md（先运行 A1）

---

### A3：handoff-note

**解决的问题**：Claude 做完一批操作后，用户不知道做了什么、哪里没做完、哪里需要手动处理。

**做什么**：自动生成交接便签，包含"已完成 / 使用资产 / 未解决 / 需人工清理"四个部分，同时写入 Figma 画布并在对话中输出纯文本版。

**触发方式**：Claude 完成写入操作后自动触发；也可主动说"生成交接便签"

---

### A4：multi-screen-stepwise

**解决的问题**：多屏流程任务一次性生成，中间出错要全部推翻重来。

**做什么**：强制分屏执行——列清单确认 → 逐屏生成 → 每屏审计 → 确认后继续 → 最后单独处理跳转逻辑。

**触发方式**：任何涉及 2 屏及以上的流程任务自动触发

---

### A5：visual-disambiguation

**解决的问题**：视觉微调（"再大一点""往左一点"）在代码/MCP 里反复迭代，效率极低。

**做什么**：检测到第 2 次以上的模糊视觉调整时，主动停止代码迭代，引导用户切换到 Figma 手动调整，调好后再同步到代码。

**触发方式**：自动触发（检测到对同一元素的二次视觉调整）

---

## 官方 Skills 说明（official-skills/）

来源：[figma/mcp-server-guide](https://github.com/figma/mcp-server-guide)

| 目录 | 原始名称 | 作用 |
|------|---------|------|
| `foundation/` | figma-use | 基础 Skill，其他 Skill 的前置 |
| `generate-design/` | figma-generate-design | 从描述生成 Figma 设计 |
| `design-system-audit/` | figma-create-design-system-rules | 创建设计系统规则 |
| `fix-design-issues/` | figma-implement-design | 将设计稿实现为代码 |

---

## 社区 Skills 说明（community-skills/）

| 目录 | 作用 |
|------|------|
| `ds-compliance-audit/` | 审计 Figma 屏幕的 Design System 合规性，输出含修复方案的报告 |

---

## 场景化模板说明（templates/）

模板是**可以直接复制粘贴给 Claude 的话术框架**，填入你的信息发送即可，不需要额外学习。

| 文件 | 适用场景 |
|------|---------|
| `component-doc-batch-generation.md` | 基于一个做好的组件文档，批量生成其他组件的同格式文档 |
| `complex-interaction-real-prototype.md` | 数据表格、多维筛选、拖拽排序等复杂交互，用代码原型验证 |
| `ai-product-interface-design.md` | AI 产品界面设计，先让真实模型跑起来，再做 Figma 设计 |

---

## Skill 依赖关系图

```
design-md-generator (A1)
          ↓ 生成 design.md
design-audit-fix-loop (A2) ← 读取 design.md
          ↓ 修复完毕
handoff-note (A3) ← 任何写入操作后自动触发
          ↑
multi-screen-stepwise (A4) → 每屏调用 A2 → 完成调用 A3

visual-disambiguation (A5) ← 独立运行，检测二次调整
```

---

## 与官方 Skills 的关系

官方 `foundation`（figma-use）Skill 是所有 Figma MCP 操作的基础，**建议先安装**。

自研 Skills 是对官方 Skills 的**流程增强**，不是替代：
- 官方 Skill 解决"怎么操作 Figma"
- 自研 Skill 解决"什么时候操作、操作完了做什么、出了问题怎么办"

---

*本工具包由 然然（Silicon Echo 播客主理人）基于实际设计生产需求定制。*
*最后更新：2026-04-20*
