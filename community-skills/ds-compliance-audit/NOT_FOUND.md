# ds-compliance-audit — 下载失败说明

## 状态

❌ **未找到 / 仓库不存在**

## 尝试的来源 URL

```
https://github.com/namikazeseb/ds-compliance-audit
```

## 失败原因

通过 `gh api repos/namikazeseb/ds-compliance-audit/contents/SKILL.md` 查询时返回 **HTTP 404**，仓库不存在或已被删除。

可能原因：
1. 仓库地址拼写有误
2. 该仓库为私有仓库，无法公开访问
3. 仓库已被删除或迁移到其他路径

## 建议操作

1. 在 GitHub 上搜索 `ds-compliance-audit` 查找正确仓库
2. 搜索关键词：`figma mcp skill design system compliance audit`
3. 如果该 Skill 是私有资源，请向所有者申请访问权限

## 下载日期

2026-04-20

## 替代方案

可使用本项目中自研的 `design-system-audit` Skill（位于 `official-skills/design-system-audit/`），该 Skill 基于官方 `figma-create-design-system-rules` 构建，提供类似的设计系统合规审查功能。
