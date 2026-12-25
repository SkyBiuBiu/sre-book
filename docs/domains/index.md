# 技术域总览

技术域按「技术对象」划分，是一级归档维度。每个域独立维护，新增或下线一个域不影响其他域。

| 域目录 | 中文名 | 状态 |
|---|---|---|
| [cloud/](cloud/index.md) | 云计算与云迁移 | 骨架已建 |
| [database/](database/index.md) | 数据库 | 骨架已建 |
| [middleware/](middleware/index.md) | 中间件 | 骨架已建 |
| [os-network/](os-network/index.md) | 操作系统与网络 | 骨架已建 |
| [observability/](observability/index.md) | 可观测性 | 骨架已建 |
| [security/](security/index.md) | 安全与合规 | 骨架已建 |
| [ai-platform/](ai-platform/index.md) | AI 平台与 Agent | 骨架已建 |

## 域内推荐结构

```text
docs/domains/<域>/
  index.md              # 域入口：范围、子主题索引、维护约定
  <组件>/               # 按具体组件拆分，如 mysql/、kafka/、tce/
    index.md            # 组件总览
    runbook-xxx.md      # 告警/故障处置
    sop-xxx.md          # 标准操作流程
    postmortem-xxx.md   # 该组件的故障复盘
```

组件目录按需创建，不预先造空目录和空文件。
