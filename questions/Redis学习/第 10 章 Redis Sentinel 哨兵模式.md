
## 快速复习

```text
主从复制已经有 Replica
↓
但 Master 挂了以后
“谁来发现、谁来接班、客户端去连谁”
还没有解决
↓
引入 Sentinel

故障判断
→ 单个 Sentinel 认为挂了：SDOWN
→ 多个 Sentinel 达到 quorum：ODOWN

确认 ODOWN 后
→ Sentinel 之间投票
→ 选出 Leader Sentinel

Leader 负责 Failover
→ 先筛健康 Replica
→ 看 replica-priority
→ 再看 replication offset
→ 选择合适 Replica 升级为新 Master

随后
→ 其他 Replica 改为复制新 Master
→ 旧 Master 恢复后也成为新 Master 的 Replica
→ 客户端通过 Sentinel 发现新的 Master
```

这一章真正解决的是：

> **主从复制解决“数据有副本”，Sentinel 解决“Master 挂了以后自动换人”。**

---

## 10.1 为什么有主从复制还需要 Sentinel

上一章我们已经有：

```text
        Master
       /      \
Replica A   Replica B
```

Master 会持续把数据同步给 Replica。

因此 Master 挂了以后，数据副本通常还在。

但这时候系统会遇到三个问题：

```text
谁发现 Master 挂了？
↓
A、B 谁来成为新的 Master？
↓
客户端以后应该连接谁？
```

如果这些事情全部人工处理：

```text
运维发现故障
↓
手动选择 Replica
↓
手动提升 Master
↓
修改其他 Replica
↓
修改应用连接地址
```

恢复时间就会比较长。

所以 Sentinel 的价值就是：

> **监控 Redis 主从结构，并在 Master 故障时自动完成 Failover。**

Sentinel 本身不是主要保存业务数据的 Redis 节点。

它更像整个主从架构的：

> **监控者 + 故障协调者。**

---

## 10.2 为什么不能只有一个 Sentinel

假设只有一个 Sentinel：

```text
Sentinel 1
↓
Master
```

Sentinel 1 突然访问不到 Master。

它可能马上认为：

> Master 挂了。

但真正原因可能只是：

```text
Sentinel 1
   X
Master
```

两者之间网络出现问题。

Master 本身其实还正常。

如果仅凭 Sentinel 1 自己的判断就切换 Master，就容易发生误判。

因此实际通常会部署多个 Sentinel：

```text
Sentinel 1
Sentinel 2
Sentinel 3
```

让多个 Sentinel 共同参与故障判断。

这就引出了：

> **SDOWN 和 ODOWN。**

---

## 10.3 SDOWN 和 ODOWN：到底是不是真的挂了

当某一个 Sentinel 长时间联系不上 Master 时，它会认为：

> **这个 Master 从我的角度看已经下线。**

这叫：

> **SDOWN，Subjectively Down，主观下线。**

也就是：

```text
Sentinel 1：
“我觉得 Master 挂了。”
```

但这只是一个 Sentinel 自己的判断，还不能马上进行故障转移。

它还会去询问其他 Sentinel。

如果达到配置的 `quorum`：

```text
足够多个 Sentinel
都认为 Master 下线
↓
ODOWN
```

这叫：

> **ODOWN，Objectively Down，客观下线。**

所以可以非常简单地记：

```text
SDOWN
→ 我觉得它挂了

ODOWN
→ 我们达到 quorum
→ 认为它真的挂了
```

这里 `quorum` 表示：

> **需要多少个 Sentinel 对 Master 下线形成足够共识。**

例如配置：

```text
quorum = 2
```

那么达到要求数量的 Sentinel 认为 Master 下线后，才会进入 ODOWN 判断。

---

## 10.4 为什么还要选 Leader Sentinel

现在假设：

```text
Master
→ 已经 ODOWN
```

系统里有：

```text
Sentinel 1
Sentinel 2
Sentinel 3
```

如果三个 Sentinel 都自己执行故障转移：

```text
Sentinel 1 → 想提升 A
Sentinel 2 → 想提升 B
Sentinel 3 → 又执行另一套操作
```

整个系统可能乱掉。

所以真正切换之前，还要解决：

> **这次 Failover 到底由哪个 Sentinel 负责？**

于是 Sentinel 之间会进行投票，选出一个：

> **Leader Sentinel。**

这个 Leader 负责组织本次故障转移。

这里一定要和“选新 Master”分开。

不是：

```text
多个 Sentinel 投票
→ 直接投票选 Replica A 当 Master
```

而是：

```text
多个 Sentinel 投票
↓
选 Leader Sentinel
↓
Leader 再去选择合适的 Replica
```

所以这一章最容易混的三个判断可以记成：

```text
quorum
→ 判断 Master 是否真的挂了

投票
→ 选哪个 Sentinel 负责 Failover

Leader
→ 再选哪个 Replica 当新 Master
```

---

## 10.5 Leader 怎么选择新的 Master

假设现在：

```text
Replica A
Replica B
Replica C
```

Leader Sentinel 不会随机选一个。

而是先判断：

> **这个 Replica 有没有资格接班。**

首先要看 Replica 是否健康。

如果某个 Replica：

```text
已经和旧 Master 断开很久
或者状态异常
```

即使它以前数据很多，也不适合作为新的 Master。

所以首先是：

```text
健康状态
↓
先排除明显不适合的 Replica
```

之后可以看：

> **replica-priority**

它可以理解成管理员人为设置的：

> “哪个 Replica 更适合将来成为 Master。”

然后在其他条件接近时，再比较上一章学过的：

> **replication offset**

例如：

```text
Replica A offset = 990
Replica B offset = 800
```

旧 Master 出故障前大约已经到 1000。

那么从数据新旧程度看：

```text
A 只落后约 10
B 落后约 200
```

A 的复制进度更靠前，通常更有优势。

所以你可以先记成：

```text
先看 Replica 是否健康
↓
再看 replica-priority
↓
条件相同时比较 replication offset
↓
尽量选择数据更接近旧 Master 的 Replica
```

这也把上一章的 offset 串起来了。

上一章：

> offset 用来判断 Replica 同步到了哪里。

这一章：

> Sentinel 可以利用复制进度辅助选择数据更新的 Replica。

---

## 10.6 Failover 到底做了什么

假设 Leader 最终选择：

```text
Replica A
```

作为新的 Master。

原来：

```text
        Master M
       /        \
Replica A    Replica B
```

Master M 已经故障。

Leader 会把 A 提升：

```text
Replica A
↓
新 Master A
```

然后还不能结束。

因为 B 原来仍然认为：

```text
我的 Master = M
```

所以 Sentinel 还要重新配置 B：

```text
Replica B
↓
改为复制 A
```

最终：

```text
Master A
   ↓
Replica B
```

这就是：

> **重新建立主从关系。**

---

### 旧 Master 恢复以后怎么办

假设旧 Master M 只是暂时故障。

过一会儿：

```text
M 又恢复了
```

这时候不能让它回来继续说：

> “我还是 Master。”

否则会出现：

```text
A：我是 Master
M：我也是 Master
```

所以旧 M 恢复以后，会被重新配置成：

> **新 Master A 的 Replica。**

最终可能变成：

```text
        Master A
       /        \
Replica B    Replica M
```

所以：

> **故障转移完成以后，新 Master 的身份不会因为旧 Master 恢复就自动被抢回去。**

---

## 10.7 客户端怎么知道 Master 已经换了

这个问题非常实际。

应用原来连接：

```text
Master M
```

但现在：

```text
M 挂了
A 成了新 Master
```

如果应用代码里把 M 的 IP 写死：

```text
客户端
↓
M
↓
一直连接失败
```

那 Sentinel 即使后台完成了 Failover，应用也用不上。

因此支持 Sentinel 的客户端会通过 Sentinel 获取：

> **当前 Master 到底是谁。**

可以先理解成：

```text
客户端
↓
询问 Sentinel
↓
“当前 Master 在哪里？”
↓
得到 Master 地址
↓
连接 Master
```

故障转移以后：

```text
原 Master = M
↓
变成
新 Master = A
```

客户端再次进行服务发现时，就可以获得：

```text
Master = A
```

然后改为连接 A。

所以 Sentinel 不只是：

> “把一个 Replica 提升成 Master。”

它还提供了：

> **Master 服务发现能力。**

---

## 这一章真正要记住的主线

```text
主从复制已经有数据副本
↓
但 Master 挂了没人自动处理
↓
Sentinel

一个 Sentinel 发现异常
↓
SDOWN
→ “我觉得挂了”

达到 quorum
↓
ODOWN
→ “我们认为真的挂了”

Master 已确认故障
↓
Sentinel 之间投票
↓
选 Leader Sentinel

Leader
↓
筛健康 Replica
↓
看 replica-priority
↓
比较 replication offset
↓
选择合适 Replica
↓
提升为新 Master

其他 Replica
↓
改跟新 Master

旧 Master 恢复
↓
也变成新 Master 的 Replica

客户端
↓
通过 Sentinel 发现当前 Master
↓
继续提供服务
```

### 第 10 章一句话收尾

> **Sentinel 建立在主从复制之上，通过 SDOWN/ODOWN 进行故障判断，通过 Sentinel 投票选出 Failover Leader，再由 Leader 选择合适的 Replica 升级为新 Master、重组主从关系，并帮助客户端发现新的 Master，从而实现 Redis 的自动故障转移。**