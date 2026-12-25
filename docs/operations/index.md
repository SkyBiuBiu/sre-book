# 运维机制

放**跨领域**的制度、流程与值班规范，不承载单一组件的处置步骤（那些归入对应技术域）。

| 文档 | 用途 |
|---|---|
| [值班与交接](oncall.md) | 排班、告警响应、交接清单 |
| [故障响应与复盘流程](incident-process.md) | 定级、升级、复盘触发与改进项跟踪 |
| [变更与发布管理](change-management.md) | 变更分级、窗口、审批、回退判据 |

## 与具体技术的边界

| 内容类型 | 归档位置 |
|---|---|
| 「Kafka 消费积压怎么处置」 | `domains/middleware/` |
| 「P1 故障多久内升级到谁」 | `operations/incident-process.md` |
| 「生产发布窗口与回滚审批规则」 | `operations/change-management.md` |
