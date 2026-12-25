# SRE Book

面向生产运维与云迁移场景的公开知识库，沉淀可直接照做的 Runbook、故障复盘、SOP 与速查手册。

!!! info "使用约定"
    所有示例均已脱敏，真实环境的地址、账号与凭据一律用占位符替代（如 `<节点IP>`、`<命名空间>`）。

## 快速导航

| 栏目 | 用途 | 入口 |
|---|---|---|
| Runbook | 告警与故障的即时处置 | [Runbook 概览](runbook/index.md) |
| 故障复盘 | 事后分析与改进项跟踪 | [复盘概览](postmortem/index.md) |
| SOP | 标准化变更与日常操作 | [SOP 概览](sop/index.md) |
| 架构 | 系统拓扑与组件职责 | [架构说明](architecture/index.md) |
| 命令速查 | 高频命令与参数解释 | [命令速查](cheatsheet/index.md) |
| 课程与实验 | 培训讲义与实验手册 | [课程与实验](courses/index.md) |

## 文档元信息约定

每篇文档建议在开头保留如下字段，便于后续做时效性巡检：

```yaml
---
title: 文档标题
tags: [runbook, linux]
owner: 维护人
updated: 2026-12-25
severity: P1
---
```

## 维护方式

1. 在 `docs/` 下新增或修改 Markdown。
2. 本地执行 `mkdocs build --strict` 确认无断链。
3. 提交到 `main`，GitHub Actions 自动构建并发布到 Pages。
