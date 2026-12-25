# SRE Book

基于 [MkDocs Material](https://squidfunk.github.io/mkdocs-material/) 构建的 SRE 知识库，由 GitHub Actions 自动发布到 GitHub Pages。

- 站点地址：https://skybiubiu.github.io/sre-book/
- 内容目录：`docs/`
- 配置：`mkdocs.yml`
- 本地预览：

```bash
pip install -r requirements.txt
mkdocs serve
```

本地严格构建（与 CI 一致）：

```bash
mkdocs build --strict
```

## 内容规范

| 类型 | 目录 | 要求 |
|---|---|---|
| 告警处置 | `docs/runbook/` | 触发条件、影响面、排查步骤、回滚方案、升级路径 |
| 故障复盘 | `docs/postmortem/` | 时间线、根因、影响、改进项（带负责人与截止日期） |
| 标准操作 | `docs/sop/` | 前置检查、步骤、验证、回退、风险提示 |
| 架构说明 | `docs/architecture/` | Mermaid 图 + 组件职责与依赖 |
| 命令速查 | `docs/cheatsheet/` | 可直接复制执行的命令 + 参数解释 |

## 安全红线

本仓库为公开仓库，**禁止**提交生产 IP、账号密码、Token、客户名称、工单原文、未脱敏日志。提交前执行：

```bash
grep -rniE '([0-9]{1,3}\.){3}[0-9]{1,3}|password|token|secret|root@' docs/
```
