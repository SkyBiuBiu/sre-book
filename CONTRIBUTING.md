# 贡献与扩展规范

## 一、归档规则

| 维度 | 说明 |
|---|---|
| 一级归档 = 技术域 | 具体知识按技术对象归入 `docs/domains/<域>/`，一篇文档只落一个域 |
| 文档类型 = frontmatter | 用 `type` 标注（runbook / postmortem / sop / architecture / cheatsheet / course），不按类型建平行目录 |
| 运维机制 = 跨领域 | `docs/operations/` 只放值班、故障响应、变更管理等制度与流程 |
| 模板库 = 不发布 | 空白模板放在仓库根 `templates/`，复制后填入 `docs/` 对应域 |

命名建议：`runbook-<问题>.md`、`sop-<操作>.md`、`postmortem-<日期>-<系统>.md`、`adr-<编号>-<主题>.md`。

## 二、增减技术域（3 步）

1. 新建 `docs/domains/<新域>/index.md`，写明定位、规划子主题与待补充项。
2. 在 `mkdocs.yml` 的 `nav` 中注册该域入口（通常加在「技术域」分组下）。
3. 同步更新 `docs/domains/index.md` 的域总览表与 `docs/index.md` 的领域地图。

下线域时反向执行上述三步，或保留入口并标注「已归档」。其他域无需改动。

## 三、frontmatter 字段

```yaml
---
title: 文档标题
tags: [标签]
domain: cloud          # 所属技术域目录名
type: runbook          # 文档类型
owner: 维护人
updated: 2026-12-25
severity: P1           # runbook / postmortem 建议填
---
```

建议每 180 天复核一次 `updated`，超期文档标为待复核或更新内容。

## 四、内容红线

本仓库为公开仓库，**禁止**提交真实生产 IP、账号密码、Token、私钥、客户名称、工单原文与未脱敏日志；一律用 `<占位符>` 替代。

提交前执行：

```bash
grep -rniE '([0-9]{1,3}\.){3}[0-9]{1,3}|password|token|secret|root@' docs/
```

## 五、构建与发布

```bash
python -m mkdocs serve            # 本地预览
python -m mkdocs build --strict   # 严格构建，断链会失败
```

通过后提交到 `main`，GitHub Actions 自动构建并发布到 https://skybiubiu.github.io/sre-book/ 。
