---
title: 示例：磁盘使用率告警
tags: [runbook, linux, storage]
owner: SRE
updated: 2026-12-25
severity: P2
---

# 示例：磁盘使用率告警

!!! warning "示例文档"
    本文仅演示 Runbook 结构与写作粒度，阈值为示意值，请按实际业务基线调整。

## 1. 触发条件

| 项 | 值 |
|---|---|
| 告警名 | `NodeDiskUsageHigh` |
| 阈值 | 挂载点使用率 ≥ 85%，持续 10 分钟 |
| 定级 | 85%~90% 为 P2；≥ 90% 或影响写入为 P1 |

## 2. 影响面

- 日志写入失败、本地临时文件创建失败、容器 `Evicted`。
- 若涉及数据盘，可能造成数据库只读或写入超时。

## 3. 排查步骤

```bash
# 查看各挂载点使用率，-h 以 human-readable 单位输出
df -hT

# 定位大目录，--max-depth=1 只看第一层，按占用排序
du -h --max-depth=1 /var 2>/dev/null | sort -hr | head -20

# 找出最近 24 小时内被修改的大文件（>100MB），排查异常增长
find /var -type f -size +100M -mtime -1 -ls
```

## 4. 处置动作

=== "日志膨胀"

    ```bash
    # 先确认日志轮转配置未失效
    journalctl --disk-usage

    # 仅清理已轮转的旧 journal，保留最近 7 天
    journalctl --vacuum-time=7d
    ```

=== "容器临时文件"

    ```bash
    # 清理无引用的镜像与构建缓存，不触碰运行中的容器
    docker image prune -f
    ```

=== "业务数据增长"

    不要直接 `rm` 数据文件。先扩容卷或迁移归档目录，再通知业务方确认保留策略。

## 5. 恢复判据

`df -hT` 中目标挂载点使用率 < 80%，且连续 2 个采集周期无告警。

## 6. 升级路径

处置 30 分钟未收敛，或使用率突破 90% 时，升级至存储负责人并同步业务Owner；涉及数据盘立即暂停变更类操作。
