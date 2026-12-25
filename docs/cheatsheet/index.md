# 命令速查

原则：**每条命令都写清参数作用**，避免半截命令在生产环境被误用。

## Linux

```bash
# 按内存占用排序前 10 个进程
ps aux --sort=-%mem | head -11

# 查看监听端口及对应进程（-t TCP，-u UDP，-l 仅监听，-n 不解析域名，-p 显示 PID）
ss -tulnp

# 实时查看磁盘 IO（1 表示每 1 秒刷新）
iostat -xz 1
```

## Kubernetes

```bash
# 查看异常 Pod 及所在节点（-A 所有命名空间，^ 取反匹配 Running）
kubectl get pod -A --field-selector=status.phase!=Running

# 查看最近事件，按时间排序，便于定位调度与镜像问题
kubectl get events -A --sort-by=.lastTimestamp | tail -30
```

## 云与网络

```bash
# 连续探测连通性，指定次数与间隔
ping -c 5 -i 1 <目标主机>

# 追踪到目标主机的路由跳数（-n 不做反向解析，速度更快）
traceroute -n <目标主机>
```
