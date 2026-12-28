

## 快速复习

```text
为什么需要主从复制？
→ RDB/AOF 只能解决“数据怎么恢复”
→ 但 Redis 挂了以后，服务还可能中断
→ 所以增加 Replica，保留在线数据副本

写入原则
→ 客户端只写 Master
→ Master 再同步给 Replica
→ 避免多个节点同时写导致冲突

第一次同步
→ 全量同步
→ RDB 基础快照
→ 再补同步期间产生的新写操作

短暂断线后
→ 优先增量同步
→ Replication ID：是不是同一条复制历史
→ offset：同步到哪里
→ backlog：缺失的数据还在不在

复制特点
→ 通常是异步复制
→ Master 和 Replica 可能短暂不一致
→ Master 未同步就宕机时，已确认写入可能丢失
```

这一章真正解决的是：

> **Redis 不只要“能恢复”，还要有在线副本，并且让副本持续跟上主节点。**

---

## 9.1 为什么有 RDB/AOF 还需要主从复制

前面学的 RDB 和 AOF，主要解决的是：

> Redis 宕机以后，数据怎么恢复。

比如：

```text
Redis 宕机
↓
重新启动
↓
加载 RDB / AOF
↓
恢复数据
```

但这里有一个明显的问题：

> 从 Redis 宕机到重新恢复完成，中间这段时间谁来提供服务？

所以只靠持久化，还不能解决单节点故障带来的服务中断。

于是就有：

```text
Master
↓
Replica
```

Master 的数据持续复制到 Replica。

这样 Redis 不再只有一份在线数据。

所以可以先记住：

> **持久化解决“宕机后能不能恢复”，主从复制解决“能不能提前准备好在线副本”。**

---

## 9.2 为什么客户端只写 Master

假设 Master 和 Replica 都允许客户端直接写。

可能出现：

```text
请求 A
→ Master 写 name = Jack

请求 B
→ Replica 写 name = Bob
```

结果：

```text
Master = Jack
Replica = Bob
```

这时就会出现一个很麻烦的问题：

> 到底哪个值才是正确的？

如果多个节点都可以独立修改数据，就必须额外解决写入冲突、顺序和版本问题。

所以 Redis 主从结构通常采用：

```text
客户端写请求
↓
Master
↓
形成统一写入顺序
↓
再同步给 Replica
```

例如：

```text
SET name Jack
SET name Bob
```

这两个命令都先经过 Master。

Master 明确顺序是：

```text
先 Jack
后 Bob
```

所以最终结果：

```text
name = Bob
```

Replica 只需要跟着 Master 的顺序同步。

因此主从复制里一个很重要的设计原则是：

> **Master 负责决定数据怎么变化，Replica 负责跟随。**

---

## 9.3 新 Replica 第一次加入：全量同步

假设 Master 已经有 1000 万个 Key，现在新加入一台空的 Replica。

它不能只同步“从现在开始的新写操作”，因为之前的数据全部没有。

所以第一次需要：

> **全量同步。**

核心思路就是：

```text
Master 当前完整数据
↓
生成 RDB 快照
↓
发送给 Replica
↓
Replica 加载
```

这时候前面学过的 RDB 就派上用场了。

因为 RDB 本身就很适合表示：

> **某一个时间点的完整数据状态。**

---

## 9.4 为什么全量同步不能只有 RDB

假设开始生成 RDB 时：

```text
name = Tom
count = 10
```

在生成和传输 RDB 的过程中，Master 仍然继续处理客户端请求：

```redis
SET name Jack
INCR count
```

于是 Master 当前已经变成：

```text
name = Jack
count = 11
```

但刚才那份 RDB 里可能还是：

```text
name = Tom
count = 10
```

所以如果 Replica 只加载 RDB，就会落后。

因此全量同步实际上需要：

```text
基础状态
+
同步期间产生的增量写操作
```

Replica：

```text
先加载 RDB
↓
再执行同步期间积累的新写命令
↓
逐渐追上 Master
```

这个思想和我们前面学过的：

> 基础快照 + 后续增量

非常相似。

但要注意：

> **这里不是在做 AOF 持久化，只是利用了“基础状态 + 增量变化”的同一种思想。**

---

## 9.5 短暂断线为什么不用重新全量同步

假设 Master 和 Replica 已经完全同步。

突然网络断了 3 秒。

这期间 Master 多了：

```text
SET A 1
SET B 2
INCR C
```

3 秒后 Replica 重新连接。

这时候如果重新同步全部 1000 万个 Key，成本显然太高。

因为 Replica 之前的数据大部分都是对的，只缺最近这 3 秒。

所以更合理的是：

> **只补缺失的那部分。**

这就是：

> **增量同步 / 部分重同步。**

---

## 9.6 offset：我同步到哪里了

Redis 需要知道 Replica 落后多少。

所以会维护复制进度，可以先理解成：

> **Replication Offset。**

例如：

```text
Master offset = 800
Replica offset = 500
```

说明 Replica 缺的是：

```text
501 ~ 800
```

所以 offset 的作用就是：

> **记录复制进度。**

很好记：

> **offset 看“跟到哪了”。**

---

## 9.7 backlog：缺失的数据还在不在

Replica 虽然知道自己缺 `501~800`，但 Master 还得真的保留这段历史。

所以 Master 会维护一段最近的复制数据：

> **Replication Backlog。**

可以把它理解成一个最近写操作的缓冲区。

例如：

```text
Master backlog：
400 ~ 800
```

Replica：

```text
offset = 500
```

那么：

```text
501 ~ 800
```

还完整存在。

所以可以直接增量同步。

但如果 Master backlog 现在只剩：

```text
700 ~ 800
```

那 `501~699` 已经被覆盖了。

这时候就没法完整补齐，只能重新全量同步。

所以：

```text
缺失数据还在 backlog
→ 增量同步

缺失数据已经不在 backlog
→ 全量同步
```

很好记：

> **backlog 看“历史还在不在”。**

---

## 9.8 Replication ID：这个进度到底属于谁

光有 offset 还不够。

比如 Replica 说：

```text
我同步到 500
```

但问题是：

> 这个 500，是跟哪个 Master 的 500？

假设：

```text
Replica：
Replication ID = AAA
offset = 500
```

重连后碰到：

```text
Master：
Replication ID = BBB
offset = 800
```

虽然 `800 > 500`，但这两个 offset 不是同一条复制历史里的位置。

所以不能直接说：

> “给我 501~800。”

因此还需要：

> **Replication ID。**

可以这么记：

```text
Replication ID
→ 看身份

offset
→ 看进度

backlog
→ 看缺失历史还在不在
```

这三个一起，才能判断能不能继续增量同步。

---

## 9.9 为什么主从之间会不一致

Redis 主从复制通常是：

> **异步复制。**

大致过程是：

```text
客户端写 Master
↓
Master 写成功
↓
先向客户端返回
↓
再持续把数据同步给 Replica
```

这样做的好处是：

> 写请求不需要每次等待 Replica，性能更好。

但代价是：

> Master 和 Replica 之间存在复制延迟。

例如：

```text
Master = Jack
Replica = Tom
```

过一小会儿 Replica 才追上。

所以如果系统做读写分离：

```text
刚写 Master
↓
马上读 Replica
```

有可能读到旧数据。

这就是：

> **复制延迟导致的短暂主从不一致。**

---

## 9.10 Master 未同步就宕机会发生什么

这是主从复制里一个很重要的问题。

假设：

```text
客户端：
SET name Jack
```

Master：

```text
已经写成功
并且返回客户端“成功”
```

但 Replica 还没同步：

```text
Replica 仍然是 Tom
```

此时 Master 突然彻底宕机。

如果之后 Replica 被提升来继续提供服务，那么数据可能变成：

```text
name = Tom
```

也就是说：

> 客户端明明已经收到“写成功”，但这次写入最终可能丢失。

根本原因就是：

> **Redis 主从复制通常是异步的。**

因此可以总结成：

```text
异步复制
→ 性能更高
→ 可用性更好
→ 但存在复制延迟
→ 极端情况下可能丢失尚未复制的已确认写入
```

这就是主从复制非常典型的 trade-off。

---

## 这一章真正要记住的主线

```text
单节点 Redis
↓
只有 RDB/AOF 还不够
↓
需要在线副本
↓
主从复制

写请求
↓
统一写 Master
↓
避免多节点写冲突

新 Replica 第一次加入
↓
全量同步
↓
RDB 基础状态 + 同步期间增量

短暂断线
↓
尽量增量同步

判断依据：
Replication ID
→ 是不是同一条复制历史

offset
→ Replica 跟到哪里

backlog
→ 缺失的数据还在不在

复制默认异步
↓
存在 replication lag
↓
Master 未同步就挂
↓
可能丢失已确认写入
```

### 第 9 章一句话收尾

> **Redis 主从复制通过“单主写入、从节点跟随”的方式维护数据副本；新从节点先进行全量同步，短暂断线后通过 Replication ID、offset 和 backlog 尽量进行增量同步，但由于复制通常是异步的，所以仍然存在复制延迟和极端情况下的数据丢失风险。**