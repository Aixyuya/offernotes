

## 快速复习

```text
为什么需要 Cluster？
→ 单个 Master 的内存和吞吐有上限
→ 主从复制只是“复制数据”，并没有把数据拆开
→ Cluster 把数据分散到多个 Master，实现水平扩展

数据怎么分？
→ Key
→ CRC16(key) % 16384
→ Hash Slot
→ Slot 再归属于某个 Master

为什么加 Slot？
→ Key 到 Slot 的映射固定
→ 扩容时只调整 Slot → Master 的归属
→ 不需要让大量 Key 重新按节点数量计算位置

请求发错节点
→ MOVED：Slot 已经正式属于其他节点
→ ASK：Slot 正在迁移，这一次临时去目标节点

多 Key 操作
→ 不同 Slot 可能 CROSSSLOT
→ Hash Tag `{xxx}` 可以让相关 Key 进入同一 Slot

Cluster 高可用
→ 每个 Master 可以有 Replica
→ 不需要 Sentinel
→ Cluster 节点自己检测故障并 Failover

故障检测
→ PFAIL：某节点怀疑故障
→ Gossip 传播故障信息
→ 多数 Master 确认后 FAIL

故障转移
→ 故障 Master 的 Replica 发起竞选
→ 向其他 Master 请求投票
→ 获得多数授权
→ 晋升为新 Master
→ 接管原 Master 的 Slot
```

这一章真正解决的是：

> **单个 Redis Master 装不下、扛不住时，怎么把数据和请求分散到多台 Redis 上，同时还保持高可用。**

---

## 11.1 为什么有主从 + Sentinel 还需要 Cluster

前面的 Sentinel 架构可以做到：

```text
Master
├─ Replica A
└─ Replica B

        +
     Sentinel
```

Master 挂了，可以自动选择 Replica 接班。

但这里有一个问题：

> Replica 保存的还是 Master 的数据副本。

比如 Master 有 1 亿个 Key：

```text
Master
→ 1 亿 Key

Replica A
→ 还是这 1 亿 Key

Replica B
→ 还是这 1 亿 Key
```

增加 Replica 解决的是：

> **副本和高可用。**

但没有解决：

> **单台 Master 内存已经放不下 1 亿 Key。**

所以我们真正需要的是：

```text
一部分 Key → Master A
一部分 Key → Master B
一部分 Key → Master C
```

这就是：

> **数据分片。**

因此：

```text
主从 + Sentinel
→ 重点解决高可用

Cluster
→ 数据分片 + 水平扩展 + 高可用
```

---

## 11.2 为什么不能直接 `hash(key) % 节点数量`

最直觉的分片办法是：

```text
hash(key) % 3
```

例如：

```text
0 → Master A
1 → Master B
2 → Master C
```

这样拿到一个 Key，可以直接算出它在哪台机器。

问题出现在扩容。

原来：

```text
hash(key) % 3
```

增加 Master D 后变成：

```text
hash(key) % 4
```

因为除数变了，大量 Key 的计算结果都会发生变化。

于是：

> **大量 Key 都需要重新定位和迁移。**

所以 Redis Cluster 不让 Key 直接和 Master 建立关系，而是在中间增加一层：

> **Hash Slot。**

---

## 11.3 Hash Slot：把 Key 和机器解耦

Redis Cluster 固定有：

> **16384 个 Hash Slot。**

Key 先计算：

```text
CRC16(key) % 16384
```

得到：

```text
0 ~ 16383
```

中的一个槽位。

所以整个关系变成：

```text
Key
↓
Hash Slot
↓
Master
```

而不是：

```text
Key
↓
Master
```

例如：

```text
user:1001
↓
slot 7000
↓
Master B
```

这里有两个关系：

```text
user:1001 → slot 7000
```

和：

```text
slot 7000 → Master B
```

这两个关系一定要分开。

---

### 为什么 Slot 能方便扩容

假设我们为了理解，暂时只有 12 个槽：

```text
0 1 2 3 4 5 6 7 8 9 10 11
```

三个 Master：

```text
A → 0 1 2 3

B → 4 5 6 7

C → 8 9 10 11
```

现在：

```text
user:1001
→ slot 7
→ Master B
```

后来增加 Master D。

Redis 不需要重新计算：

```text
user:1001
```

属于哪个 Slot。

它仍然：

```text
user:1001
→ slot 7
```

只需要把：

```text
slot 7 → B
```

改成：

```text
slot 7 → D
```

然后把 **slot 7 中的数据整体从 B 迁移到 D**。

所以扩容改变的是：

> **Slot → Master 的归属。**

而不是：

> **Key → Slot 的映射。**

这就是 Hash Slot 最核心的设计价值。

---

## 11.4 为什么是 16384 个 Slot

这里不要把 `16384` 理解成：

> Redis 最多只能有 16384 个 Key。

完全不是。

一个 Slot 可以存很多很多 Key。

`16384` 指的是：

> **逻辑分区数量。**

为什么不能特别少？

```text
Slot 太少
↓
每个 Slot 数据量很大
↓
扩容时迁移一个 Slot
→ 一次搬很多数据
↓
迁移粒度太粗
```

为什么不无限多？

```text
Slot 太多
↓
Cluster 需要维护更多槽位元数据
↓
节点之间传播槽位信息的成本增加
```

所以 16384 可以理解为：

> **分片粒度和集群通信、元数据成本之间的工程折中。**

不需要认为它是某个数学公式推导出来的“唯一最优值”。

---

## 11.5 请求发错节点：MOVED

假设：

```text
user:1001
→ slot 7

slot 7
→ Master D
```

但客户端还把：

```redis
GET user:1001
```

发给 Master B。

B 不会先发现：

> “我这里没有这个 Key，所以猜它可能在 D。”

而是：

```text
收到 user:1001
↓
算出 slot 7
↓
查看 Cluster 槽位映射
↓
slot 7 不归我
↓
归 Master D
```

于是 B 返回：

> **MOVED**

告诉客户端：

> 这个 Slot 已经正式由 D 负责，以后去 D。

所以 MOVED 判断的是：

> **Slot 的正式归属。**

不是：

> Key 到底存不存在。

---

### 如果 D 里面也没有这个 Key 呢？

仍然完全正常。

例如：

```text
user:999999
→ slot 7
→ slot 7 归 D
```

B 仍然会返回 MOVED。

客户端到 D：

```redis
GET user:999999
```

D 真正查询以后发现：

```text
不存在
```

才返回 nil。

所以一定分清：

```text
这个 Key 应该由谁负责？
→ 看 Slot

这个 Key 实际存不存在？
→ 到负责该 Slot 的节点查询
```

---

## 11.6 Slot 正在迁移：ASK

MOVED 处理的是：

> **Slot 已经正式换主人。**

但扩容时 Slot 不可能瞬间把所有 Key 都搬完。

例如：

```text
slot 7
正在 B → D
```

此时可能：

```text
user:1001 → 已经搬到 D
user:1002 → 还在 B
```

所以迁移过程中，B 收到请求时，如果 Key 还在自己这里：

> B 可以继续处理。

如果这个 Key 已经不在 B，而 Slot 正在向 D 迁移：

> B 可以返回 **ASK**，让客户端这一次去 D 尝试。

所以：

```text
MOVED
→ Slot 已经正式属于 D
→ 后续应该更新槽位映射

ASK
→ Slot 仍处于迁移阶段
→ 这一次临时去 D
→ 不代表正式归属已经完全切换
```

最好记的一句话：

> **MOVED 是正式重定向，ASK 是迁移过程中的临时重定向。**

而且 ASK 也不意味着：

> “D 一定有这个 Key。”

如果 D 里也没有：

> 最终仍然返回不存在。

---

## 11.7 多 Key 操作为什么会 CROSSSLOT

Cluster 把不同 Key 分散到了不同 Slot。

例如：

```text
user:1001 → slot 3 → Master A

user:1002 → slot 9 → Master B
```

分别 GET：

```redis
GET user:1001
GET user:1002
```

没有问题。

但如果执行：

```redis
MGET user:1001 user:1002
```

这一条命令需要同时处理两个 Key。

问题来了：

```text
一个 Key 在 A
另一个 Key 在 B
```

Redis Cluster 不会自动：

```text
拆命令
↓
A 查一半
B 查一半
↓
再替你合并
```

因此对于要求 Key 在同槽的多 Key 操作，跨槽时可能出现：

> **CROSSSLOT。**

---

## 11.8 Hash Tag：让相关 Key 强制进入同一个 Slot

Redis 提供：

> **Hash Tag**

例如：

```text
user:{1001}:profile
user:{1001}:settings
```

计算 Slot 时，会使用 `{1001}` 这一部分进行哈希。

因此两个 Key：

```text
{1001}
{1001}
```

相同，就一定进入同一个 Slot。

这样就可以让真正需要一起操作的数据：

```text
profile
settings
```

被安排到同一节点。

所以可以记：

> **相同 Hash Tag → 一定同槽。**

而不同 Hash Tag：

```text
{1001}
{1002}
```

不保证同槽，设计时应该认为它们可能落在不同槽。

---

### Hash Tag 也不能乱用

如果所有 Key 都写：

```text
{user}:1001
{user}:1002
{user}:1003
...
```

Redis 计算 Slot 时全都看到：

```text
{user}
```

于是所有数据：

```text
→ 同一个 Slot
→ 同一个 Master
```

Cluster 本来是为了把压力分散：

```text
A
B
C
```

结果你自己又把大量数据塞到 A。

所以 Hash Tag 适合：

> **确实需要多 Key 一起操作的一组相关数据。**

而不是整个业务全部使用同一个 Tag。

---

## 11.9 Cluster 里的 Master-Replica

Cluster 做了数据分片，但 Master 还是会挂。

因此 Cluster 里依然可以有：

```text
Master A
└─ Replica A1

Master B
└─ Replica B1

Master C
└─ Replica C1
```

注意 Replica A1 不是复制整个 Cluster。

它主要复制：

> **Master A 负责的那个分片。**

比如：

```text
Master A
→ 负责 slot 0~5000

Replica A1
→ 复制 A 的这部分数据
```

所以某一个 Master 挂了，它自己的 Replica 可以接管对应 Slot。

---

## 11.10 Cluster 为什么不需要 Sentinel

这也是这一章很容易混的地方。

Sentinel 模式：

```text
Master
├─ Replica
└─ Replica

+
Sentinel 集群
```

由 Sentinel：

> 监控、判断故障、组织 Failover。

但 Redis Cluster 已经把这些高可用能力集成进 Cluster 本身。

所以：

```text
Redis Cluster
→ 不再额外依赖 Sentinel
```

Cluster 节点自己：

```text
互相通信
↓
发现故障
↓
确认故障
↓
Replica 参加 Failover
↓
选出新 Master
```

因此可以记：

> **Sentinel 是“不分片的主从高可用”；Cluster 是“分片 + 自带高可用”。**

---

## 11.11 Cluster Bus 和 Gossip

Cluster 中节点之间不是彼此陌生的。

它们会通过：

> **Cluster Bus**

进行节点之间的通信。

可以先区分：

```text
客户端 ↔ Redis
→ GET / SET 等业务请求

Redis Cluster 节点 ↔ 节点
→ Cluster Bus
→ 心跳、拓扑、故障、Failover 等信息
```

但如果每个节点每次都把：

> “整个集群全部状态”

完整广播给所有节点，Cluster 越大，通信成本也越大。

所以 Redis Cluster 使用：

> **Gossip 思想。**

也就是：

```text
A 和 B 通信
↓
除了告诉 B“我还活着”
↓
还顺带带上一部分其他节点的信息
```

然后这些信息继续传播。

最终：

> 集群中的节点逐渐获得整个 Cluster 的状态。

所以：

> **Cluster Bus 是通信通道，Gossip 是传播集群状态的一种方式。**

---

## 11.12 PFAIL 和 FAIL：Cluster 怎么判断节点挂了

假设 Master B 出现问题。

Master A 很长时间联系不上 B。

A 不能立刻说：

> “B 已经彻底挂了。”

因为也可能只是：

```text
A ↔ B
```

之间网络异常。

所以 A 首先把 B 标记为：

> **PFAIL，Possible Failure**

可以理解成：

> **我怀疑 B 挂了。**

这和 Sentinel 的 SDOWN 很像。

```text
Sentinel：
SDOWN
→ 我认为它挂了

Cluster：
PFAIL
→ 我怀疑它挂了
```

---

通过 Gossip，A 会得到其他 Master 对 B 的故障报告。

比如：

```text
A：B 有问题
C：我也联系不上 B
D：我也认为 B 有问题
```

当形成足够的 **Master 多数判断**：

```text
PFAIL
↓
FAIL
```

意味着：

> 集群已经确认 B 故障。

所以可以记：

```text
PFAIL
→ 单节点怀疑

Gossip
→ 传播故障报告

多数 Master 确认
→ FAIL
```

---

## 11.13 Master FAIL 以后谁来接班

假设：

```text
Master A → FAIL

Replica A1
Replica A2
```

这里和 Sentinel 模式存在一个非常重要的区别。

Sentinel 是：

```text
Sentinel 之间投票
↓
选 Leader Sentinel
↓
Leader 再选择 Replica
```

而 Cluster 不是。

Cluster 中：

```text
A 的 Replica
↓
参加 Failover 竞选
↓
候选 Replica 向其他 Master 请求投票
```

比如：

```text
Replica A1
→ 向 Master B、C、D 请求授权
```

其他 Master 本来就通过 Cluster Bus / Gossip 知道：

```text
A1 是谁
A1 是 A 的 Replica
A 已经 FAIL
```

所以它们可以判断这次竞选是否合法。

候选 Replica 获得：

> **多数 Master 的授权票**

以后，就可以晋升：

```text
Replica A1
↓
新 Master A1
↓
接管旧 Master A 的 Slot
```

所以这里一定记住：

> **Cluster 不是 Replica 之间互相投票，而是候选 Replica 向其他 Master 请求投票。**

---

## 11.14 Sentinel 和 Cluster 的选举千万不要混

这是这一章最重要的对比之一。

### Sentinel

```text
Master 故障
↓
Sentinel 之间投票
↓
选 Leader Sentinel
↓
Leader 选择合适 Replica
↓
Replica → 新 Master
```

### Cluster

```text
Master 故障
↓
原 Master 的 Replica 参加竞选
↓
候选 Replica 向其他 Master 请求投票
↓
获得多数 Master 授权
↓
Replica → 新 Master
↓
接管原来的 Slot
```

一句话记：

> **Sentinel：先选裁判，再由裁判选接班人。**  
> **Cluster：接班人自己参选，由其他 Master 授权。**

---

# 这一章真正要记住的主线

```text
单 Master 容量 / 吞吐不够
↓
Cluster

Key
↓
CRC16(key) % 16384
↓
Hash Slot
↓
Master

扩容
↓
Key → Slot 不变
↓
只调整 Slot → Master
↓
迁移部分 Slot

请求发错
→ MOVED

正在迁移
→ ASK

多 Key 跨槽
→ CROSSSLOT
→ Hash Tag

Master 仍可能故障
↓
每个 Master 可配置 Replica
↓
Cluster 自带高可用

节点之间
→ Cluster Bus + Gossip

单节点怀疑故障
→ PFAIL

多数 Master 确认
→ FAIL

故障 Master 的 Replica
↓
向其他 Master 请求投票
↓
获得多数授权
↓
晋升新 Master
↓
接管原 Slot
```

## 第 11 章一句话收尾

> **Redis Cluster 通过固定的 16384 个 Hash Slot 把数据分散到多个 Master，实现水平扩展；扩缩容时通过迁移 Slot 调整数据分布，请求发错时使用 MOVED/ASK 重定向，同时通过 Master-Replica、Cluster Bus、Gossip、PFAIL/FAIL 和 Replica 选举机制实现集群自身的高可用和故障转移。**