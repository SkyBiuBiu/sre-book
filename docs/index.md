# SRE Book

生产运维与云迁移知识库。按**技术域**归档具体知识，按**运维机制**组织跨领域流程，所有内容以可执行的命令、判据和模板为准。

!!! info "归档原则"
    一篇具体文档只归入一个技术域，用 frontmatter 的 `type` 标注文档类型（runbook / postmortem / sop / architecture / cheatsheet / course）。跨领域的制度与流程放「运维机制」，避免同一内容多处重复。

<div class="book-hero">
  <div class="book-hero__meta">系统教材 · 18/18 章 · 204 张插图 · CC0-1.0</div>
  <div class="book-hero__title">Kubernetes in Action, Second Edition</div>
  <div class="book-hero__desc">Marko Lukša &amp; Kevin Conner 著，中文译本完整收录。从容器与 Pod 到 Service、Ingress、Deployment，按五部分 18 章系统阅读，可作为云计算与容器方向的配套教材。</div>
  <a class="book-hero__cta" href="books/k8s-in-action-2e/">开始阅读</a>
</div>

## 领域地图

| 技术域 | 覆盖范围 | 入口 |
|---|---|---|
| 云计算与云迁移 | 公有云、私有云（TCE）、容器平台、迁移与切换 | [进入](domains/cloud/index.md) · [K8s 教材](books/k8s-in-action-2e/index.md) |
| 数据库 | 关系型、分布式、OLAP、备份与数据迁移 | [进入](domains/database/index.md) |
| 中间件 | 缓存、消息队列、网关、注册中心、搜索 | [进入](domains/middleware/index.md) |
| 操作系统与网络 | Linux、TCP/DNS/TLS、负载均衡、存储 | [进入](domains/os-network/index.md) |
| 可观测性 | 监控、日志、链路追踪、告警与 SLO | [进入](domains/observability/index.md) |
| 安全与合规 | 权限、密钥证书、审计、脱敏与基线 | [进入](domains/security/index.md) |
| AI 平台与 Agent | 模型服务、Agent 运行时、MCP 与 Skill | [进入](domains/ai-platform/index.md) |

## 其他栏目

| 栏目 | 用途 | 入口 |
|---|---|---|
| 运维机制 | 值班、故障响应、复盘流程、变更管理 | [进入](operations/index.md) |
| 架构与方案 | 架构决策记录、迁移方案、演进路线 | [进入](architecture/index.md) |
| 命令速查 | 跨领域高频命令与参数解释 | [进入](cheatsheet/index.md) |
| 课程与实验 | 培训讲义、实验手册、讲师素材 | [进入](courses/index.md) |

## 如何扩展

领域随实际项目增减，操作步骤见 [CONTRIBUTING.md](https://github.com/SkyBiuBiu/sre-book/blob/main/CONTRIBUTING.md)：新增域目录 → 建 `index.md` → 在 `mkdocs.yml` 注册导航。无需改动其他域。
