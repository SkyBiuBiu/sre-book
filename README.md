# SRE Book

基于 [MkDocs Material](https://squidfunk.github.io/mkdocs-material/) 构建的 SRE 知识库，按技术域组织内容，由 GitHub Actions 自动发布到 GitHub Pages。

- 站点地址：https://skybiubiu.github.io/sre-book/
- 内容目录：`docs/`
- 空白模板：`templates/`（不发布，复制后填入 `docs/` 对应域）
- 扩展与归档规范：[CONTRIBUTING.md](CONTRIBUTING.md)

## 领域体系

| 分组 | 目录 | 说明 |
|---|---|---|
| 技术域 | `docs/domains/` | 云计算与迁移、数据库、中间件、操作系统与网络、可观测性、安全与合规、AI 平台与 Agent |
| 运维机制 | `docs/operations/` | 值班交接、故障响应与复盘流程、变更管理 |
| 方案与沉淀 | `docs/architecture/`、`docs/cheatsheet/`、`docs/courses/` | 架构决策、通用命令速查、课程与实验 |

具体文档按技术域归档，用 frontmatter `type` 标注类型；领域增减步骤见 `CONTRIBUTING.md`。

## 书籍专题

`docs/books/k8s-in-action-2e/` 收录《Kubernetes in Action, Second Edition》中文译本（18 章全、204 张图，原译本 CC0-1.0，译者 hezhengdong）。内容迁入自 [SkyBiuBiu/k8s-in-action-2e](https://github.com/SkyBiuBiu/k8s-in-action-2e)，保留原书章节体系与署名/授权文件 `LICENSE`；引擎由 Zensical 适配为 MkDocs Material。原译本站点仍独立运行，互不影响。

## 本地预览与构建

```bash
pip install -r requirements.txt
mkdocs serve
mkdocs build --strict
```

## 安全红线

本仓库为公开仓库，**禁止**提交真实生产 IP、账号密码、Token、客户名称、工单原文与未脱敏日志。提交前执行：

```bash
grep -rniE '([0-9]{1,3}\.){3}[0-9]{1,3}|password|token|secret|root@' docs/
```
