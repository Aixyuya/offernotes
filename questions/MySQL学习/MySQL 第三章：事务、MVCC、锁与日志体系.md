

## 0. 快速复习 / 章节地图

这一章其实只讲一个故事：

```text
为什么需要事务？
    ↓
事务并发以后为什么会出问题？
    ↓
数据库如何通过隔离级别解决？
    ↓
RR 为什么能做到可重复读？
    ↓
MVCC：undo log + 版本链 + Read View
    ↓
如果不只是“读”，而是真的要修改数据怎么办？
    ↓
当前读 + 锁
    ↓
Record / Gap / Next-Key Lock
    ↓
多个事务抢锁又可能产生死锁
    ↓
事务提交后，断电又怎么办？
    ↓
redo log + WAL
    ↓
为什么还有 binlog？
    ↓
复制 / 恢复 + 两阶段提交
    ↓
进一步形成 MySQL 主从复制
```

三个日志先记一句：

```text
undo log
→ 回到过去
→ 回滚 + MVCC

redo log
→ 把已经做过的事情重新做出来
→ 崩溃恢复 + 持久性

binlog
→ 记录数据库发生过哪些变更
→ 主从复制 + 时间点恢复
```

---

# 1. 事务：为什么数据库需要把多个操作绑在一起？

## 1.1 从银行转账开始

假设：

```text
张三：1000
李四：500
```

张三给李四转 100：

```sql
UPDATE account
SET balance = balance - 100
WHERE id = 1;

UPDATE account
SET balance = balance + 100
WHERE id = 2;
```

如果第一条执行成功：

```text
张三：900
```

然后系统突然出错，第二条没执行：

```text
李四：500
```

那么总金额：

```text
1500 → 1400
```

系统就坏了。

所以我们不能把这两条 SQL 当成两个完全独立的操作，而应该把它们看成：

> 一个逻辑整体。

于是有：

```sql
BEGIN;

UPDATE ...;
UPDATE ...;

COMMIT;
```

中途失败：

```sql
ROLLBACK;
```

这就是事务最直接的意义：

> **一组操作，要么整体成功，要么整体失败。**

---

## 1.2 ACID 不要死背，要从问题理解

### A：Atomicity，原子性

关注：

> 事务有没有只执行一半。

转账必须是：

```text
张三 -100
李四 +100
```

一起成功，或者一起撤销。

不能只完成一半。

---

### C：Consistency，一致性

关注：

> 事务执行前后，数据是否仍然满足正确规则。

例如：

```text
事务前：
1000 + 500 = 1500

事务后：
900 + 600 = 1500
```

数据库状态仍然合理。

一致性更像最终目标，它依赖：

```text
原子性
+ 隔离性
+ 持久性
+ 数据库约束
+ 正确业务逻辑
```

共同保证。

---

### I：Isolation，隔离性

如果很多事务同时执行，一个事务不应该随意看到另一个事务未完成的中间状态。

否则：

```text
A 正在修改
B 看到了 A 尚未提交的数据
```

B 就可能基于一个未来会被回滚的数据继续做业务。

所以需要控制：

> 并发事务之间到底能互相看到多少。

这就引出了后面的**隔离级别**。

---

### D：Durability，持久性

如果事务已经：

```sql
COMMIT;
```

数据库就已经承诺：

> 修改成功。

那么即使：

```text
断电
宕机
重启
```

这次修改也不能消失。

这一点后面主要由：

```text
redo log
```

来解决。

---

# 2. 并发事务：为什么需要隔离级别？

事务单独运行没什么问题。

真正麻烦的是：

> 很多事务同时执行。

这时主要会出现三个经典问题。

---

## 2.1 脏读：读到了别人还没提交的数据

初始：

```text
balance = 1000
```

事务 A：

```text
1000 → 900
还没 COMMIT
```

事务 B 却已经读到：

```text
900
```

随后 A：

```sql
ROLLBACK;
```

真实数据重新变成：

```text
1000
```

那么 B 之前读到的 900 就是一个从未真正提交的数据。

所以：

> **脏读 = 读取了其他事务尚未提交的数据。**

核心问题：

```text
未提交
```

---

## 2.2 不可重复读：同一行前后变了

事务 A：

```text
第一次读：
balance = 1000
```

事务 B：

```text
1000 → 900
COMMIT
```

事务 A 再读：

```text
第二次：
balance = 900
```

同一个事务里：

```text
第一次1000
第二次900
```

所以：

> **不可重复读 = 同一事务多次读取同一行，前后值不同。**

危险在于：

```text
事务前半段基于1000计算
事务后半段基于900计算
```

一个事务内部可能使用两个不同状态的数据。

---

## 2.3 幻读：同一个范围查出来的“集合”变了

事务 A：

```sql
SELECT *
FROM user
WHERE age >= 18;
```

第一次：

```text
10条
```

事务 B：

```sql
INSERT INTO user(...)
VALUES (..., age=20);

COMMIT;
```

A 再执行同样的范围查询：

```text
11条
```

所以：

> **幻读关注的是查询结果集合发生变化。**

最简单地区分：

```text
不可重复读
→ 同一行内容变了

幻读
→ 满足条件的记录集合变了
```

---

# 3. 四种隔离级别：数据库在安全与并发之间做权衡

隔离越强，事务之间越不容易互相干扰，但并发能力通常越弱。

顺序：

```text
Read Uncommitted
        ↓
Read Committed
        ↓
Repeatable Read
        ↓
Serializable
```

---

## 3.1 RU：Read Uncommitted

允许：

> 读取别人未提交的数据。

所以：

```text
脏读都可能发生
```

隔离最弱。

---

## 3.2 RC：Read Committed

只能读取：

> 已经提交的数据。

所以：

```text
脏读解决
```

但是：

```text
A第一次读1000

B改成900并提交

A第二次读900
```

所以：

```text
不可重复读仍可能发生
```

---

## 3.3 RR：Repeatable Read

RR 希望：

> 同一个事务中的多次快照读，看到一致的数据版本。

例如：

```text
A第一次：1000

B：
1000 → 900
COMMIT

A第二次：
仍然1000
```

这就产生了一个问题：

> 数据库最新明明已经是 900，A 为什么还能看到 1000？

这就是下一节 MVCC 要解决的核心问题。

---

## 3.4 Serializable

最强隔离级别。

可以粗略理解为：

> 尽量让事务像排队一样串行执行。

安全性高，但并发性能通常较低。

第一轮面试知道这个程度即可。

---

# 4. MVCC：为什么别人已经改成 900，我还能看到 1000？

MVCC 全称：

> **Multi-Version Concurrency Control，多版本并发控制**

核心思想其实很简单：

> 一条数据修改以后，不是只保留“最新值”这一个概念，而是保留历史版本，让不同事务看到自己应该看到的版本。

例如：

```text
最新：
900

旧版本：
1000
```

新事务可能看到：

```text
900
```

而一个较早的 RR 事务仍然可以看到：

```text
1000
```

这样读操作很多时候就不需要长期阻塞写操作。

---

## 4.1 undo log：旧版本从哪里来？

假设：

```text
1000 → 900
```

MySQL 不能把 1000 直接彻底丢掉。

因为它至少有两个用途。

第一：

```text
事务需要 ROLLBACK
```

那必须能：

```text
900 → 1000
```

第二：

```text
MVCC中的旧事务
```

可能仍然应该看到：

```text
1000
```

所以 undo log 的两个核心作用：

```text
undo log
├─ 事务回滚
└─ MVCC 历史版本
```

---

## 4.2 版本链：一行数据可以一路找到以前的版本

假设一行数据被不断修改：

```text
1000
 ↓
900
 ↓
800
```

可以粗略理解成：

```text
当前版本：
balance = 800
DB_TRX_ID = 20
      ↓ roll_pointer

旧版本：
balance = 900
DB_TRX_ID = 10
      ↓

更旧：
balance = 1000
```

其中：

```text
DB_TRX_ID
```

表示：

> 哪个事务生成了当前记录版本。

而：

```text
roll_pointer
```

帮助找到 undo 中的旧版本。

于是历史版本串成一条：

> 版本链。

---

## 4.3 Read View：历史版本这么多，我到底该看哪个？

版本链只解决：

> 旧版本在哪里？

但还没解决：

> 当前事务有资格看到哪个？

所以需要：

> **Read View**

你可以把 Read View 理解成：

> 当前事务在某个时刻给系统拍的一张“事务状态照片”。

这张照片记录：

> 当时哪些事务还没提交，哪些版本对我来说太新。

第一轮面试只需要理解四个概念。

### creator_trx_id

就是：

> 创建 Read View 的事务自己是谁。

如果某个版本就是自己刚改出来的：

```text
版本 DB_TRX_ID
=
creator_trx_id
```

那自己当然可以看到。

---

### m_ids

表示：

> 创建 Read View 时仍然活跃、尚未提交的事务集合。

如果某个版本由：

```text
trx_id = 20
```

产生，而当时：

```text
20 ∈ m_ids
```

说明创建快照时事务 20 还没提交。

那么这个版本：

```text
不可见
```

---

### min_trx_id

可以理解为：

> 当前活跃事务里最老的那批事务边界。

如果某个版本的事务 ID 比它还老很多，通常意味着：

> 在这张快照创建之前就已经完成。

所以通常可见。

---

### max_trx_id

可以理解为：

> 创建 Read View 时，之后才会分配出去的事务 ID 边界。

如果：

```text
版本 trx_id >= max_trx_id
```

说明：

> 生成这个版本的事务，在我拍快照时甚至还没有开始。

那当然：

```text
不可见
```

---

## 4.4 Read View 怎么和版本链配合？

事务查询一行数据：

```text
先看最新版本
↓
判断这个版本对当前 Read View 是否可见
```

如果可见：

```text
直接返回
```

如果不可见：

```text
沿 roll_pointer
↓
去 undo 找上一个版本
↓
再次判断
```

直到找到：

```text
第一个当前事务可见的版本
```

所以 MVCC 的完整主线是：

```text
undo log
→ 保存历史版本

版本链
→ 把历史版本串起来

Read View
→ 判断哪个版本能看
```

---

# 5. RC 和 RR 的真正区别：Read View 什么时候变？

这块是 MVCC 面试最核心的地方。

---

## 5.1 RC：每次快照读重新拍照

事务 A：

```text
第一次 SELECT
→ 创建 Read View 1
→ 看到1000
```

事务 B：

```text
1000 → 900
COMMIT
```

事务 A 第二次查询：

```text
重新创建 Read View 2
```

此时 B 已经提交。

所以：

```text
900 对新的 Read View 可见
```

于是 A 第二次读：

```text
900
```

因此：

> **RC 每次快照读看到的是“当前已经提交的世界”。**

所以会出现不可重复读。

---

## 5.2 RR：第一次快照读拍照，后面一直用这张照片

事务 A：

```text
第一次 SELECT
→ 创建 Read View 1
→ 看到1000
```

事务 B：

```text
1000 → 900
COMMIT
```

事务 A 第二次普通 SELECT：

```text
仍然使用 Read View 1
```

对于这张旧照片来说：

```text
900 太新 / 当时还未提交
→ 不可见
```

于是：

```text
900 ❌
↓
沿 undo 版本链
↓
1000 ✅
```

最终：

```text
仍然返回1000
```

这就是 RR 能做到可重复读的原因。

---

## 5.3 一个面试容易抠的细节

RR 的 Read View 通常不是：

```sql
BEGIN;
```

那一刻就一定创建。

而是：

```text
事务第一次快照读
```

时创建。

所以：

```sql
BEGIN;

-- 不一定已经产生 Read View

SELECT ...;
-- 第一次 consistent read
-- 创建 Read View
```

---

# 6. 快照读和当前读：MVCC 不是所有查询都看旧版本

到这里很容易产生一个问题：

> 如果 RR 总看旧版本，那 UPDATE 怎么办？

UPDATE 当然不能对着旧照片改。

所以要区分：

---

## 6.1 快照读

普通：

```sql
SELECT ...
```

通常属于：

> 快照读。

它可以通过：

```text
Read View + undo
```

读取历史版本。

可以理解成：

> “我只是看看。”

---

## 6.2 当前读

例如：

```sql
SELECT ... FOR UPDATE;

UPDATE ...;

DELETE ...;
```

需要的是：

> 当前最新可用版本。

因为它准备：

```text
锁
修改
删除
```

当前数据。

所以：

```text
快照读
→ 看自己的历史快照

当前读
→ 看最新数据并配合锁
```

例如 RR 下：

```text
A普通SELECT → 1000

B修改并提交 → 900

A再普通SELECT → 1000

A执行SELECT ... FOR UPDATE
→ 900
```

这并不矛盾。

---

# 7. 锁：当两个事务真的要修改同一份数据时怎么办？

MVCC 很适合解决很多读写并发问题。

但如果：

```text
A想改 id=1
B也想改 id=1
```

就不能两个人同时随便改。

于是需要锁。

---

## 7.1 X Lock：为什么第二个 UPDATE 要等？

事务 A：

```sql
UPDATE account
SET balance = 900
WHERE id = 1;
```

还没提交。

事务 B：

```sql
UPDATE account
SET balance = 800
WHERE id = 1;
```

B 会等待。

因为 A 已经对对应记录取得：

> **X Lock，排他锁。**

直到 A：

```text
COMMIT
或
ROLLBACK
```

释放锁，B 才能继续。

---

## 7.2 InnoDB 的行锁本质上锁的是索引记录

这一点很重要。

例如：

```sql
UPDATE user
SET ...
WHERE id = 101;
```

如果 `id` 是主键：

```text
通过 PRIMARY B+Tree
↓
找到 id=101
↓
锁对应索引记录
```

所以所谓：

> “行锁”

更底层地说：

> **和索引记录密切相关。**

---

## 7.3 如果通过二级索引更新呢？

假设：

```sql
INDEX(age)
```

二级索引：

```text
age=20 → id=101
age=20 → id=205
```

执行：

```sql
UPDATE user
SET name='Bob'
WHERE age=20;
```

大致：

```text
扫描 idx_age
↓
找到 (20,101)、(20,205)
↓
涉及相关二级索引记录
↓
取出主键101、205
↓
回到聚簇索引
↓
找到并锁对应聚簇记录
↓
UPDATE
```

不是：

```text
把整个主键索引都锁住
```

也不是：

```text
把101到205全部锁住
```

而是对应的记录。

---

# 8. Record、Gap、Next-Key：为什么光锁已有记录还不够？

## 8.1 Record Lock：锁已经存在的点

索引：

```text
10   20   30
```

Record Lock 可以锁：

```text
20 🔒
```

所以可以记：

> **Record Lock = 锁点。**

---

## 8.2 为什么范围查询还需要 Gap Lock？

事务 A：

```sql
SELECT *
FROM user
WHERE id BETWEEN 10 AND 20
FOR UPDATE;
```

假设已有：

```text
10
12
15
18
20
```

如果只锁这些已有记录：

```text
10 🔒
12 🔒
15 🔒
18 🔒
20 🔒
```

那别人仍然可能插：

```text
16
17
19
```

因为这些记录原本不存在：

> 没有 Record 可以提前锁。

所以还需要锁：

> 索引记录之间的空隙。

---

## 8.3 Gap Lock：锁缝

例如：

```text
10          20
●-----------●
```

锁：

```text
(10,20)
```

主要作用：

> 防止别人向这个 gap 中插入新的索引记录。

所以：

> **Gap Lock = 锁缝。**

---

## 8.4 Next-Key Lock：缝 + 右边那个点

可以先理解：

```text
Next-Key Lock
=
Gap Lock
+
Record Lock
```

例如：

```text
(10,20]
```

表示：

```text
(10,20)
这个间隙

+

20
这条记录
```

所以一句话：

```text
Record
→ 点

Gap
→ 缝

Next-Key
→ 缝 + 右边的点
```

对于：

```text
唯一索引 + 精确等值
```

锁通常可以更精准。

而：

```text
非唯一索引
范围查询
```

则更容易涉及 Gap / Next-Key Lock。

---

# 9. 死锁：锁解决了并发冲突，又带来了新问题

假设：

事务 A：

```text
先锁 id=1
然后想锁 id=2
```

事务 B：

```text
先锁 id=2
然后想锁 id=1
```

于是：

```text
A 拿着1，等2

B 拿着2，等1
```

形成：

```text
A 等 B
B 又等 A
```

这就是：

> **死锁。**

---

## 9.1 锁等待和死锁不是一回事

普通锁等待：

```text
A拿着1
B等1
```

只要 A 提交：

```text
B就能继续
```

所以只是：

> 单向等待。

死锁：

```text
A等B
B又等A
```

形成循环。

---

## 9.2 怎么减少死锁？

最重要的一条：

> **不同事务按照相同顺序获取锁。**

不要：

```text
A：1 → 2
B：2 → 1
```

而是：

```text
A：1 → 2
B：1 → 2
```

这样 B 一开始就在 1 上等待，还没有机会占住 2。

此外：

```text
事务尽量短
使用合适索引
减少一次事务锁住的数据量
```

都可以降低冲突概率。

---

# 10. redo log：事务已经提交，为什么数据页可以晚点刷磁盘？

现在进入事务的另一个问题：

> 并发解决了，但机器突然宕机怎么办？

假设：

```text
磁盘：
balance = 1000

Buffer Pool：
balance = 900
```

内存中的 Page 已经修改，但磁盘还没更新。

这时候这个 Page 叫：

> **Dirty Page，脏页。**

如果事务已经 COMMIT，而机器马上断电：

```text
Buffer Pool 丢失
```

那 900 就没了。

这会违反：

> Durability。

所以需要：

> **redo log**

---

## 10.1 redo log 的作用

redo log 保存：

> 足以把这次修改重新恢复出来的信息。

于是：

```text
磁盘 Page = 1000

redo 已经持久化
```

机器崩溃。

重启：

```text
读取磁盘 Page
+
应用 redo
↓
恢复到900
```

所以：

> **redo = 重做。**

主要解决：

```text
Crash Recovery
+
Durability
```

---

## 10.2 为什么不每次 COMMIT 都直接把 Page 刷盘？

因为数据 Page 可能散落在磁盘各处。

每次事务都要求：

```text
立刻随机写很多数据页
```

性能很差。

所以 InnoDB 使用：

> **WAL：Write-Ahead Logging**

核心思想：

```text
先保证恢复日志
↓
事务可以提交

真正的数据页
↓
以后合适时机再刷盘
```

于是同时获得：

```text
性能
+
持久性
```

---

# 11. binlog：既然有 redo，为什么还要另一套日志？

redo 属于：

```text
InnoDB
```

它主要解决：

> 本机 crash recovery。

但数据库还有另外两个需求：

```text
主从复制
数据恢复
```

于是 MySQL Server 层还有：

> **binlog**

---

## 11.1 binlog 的两个核心用途

第一：

```text
Master
↓
产生 binlog
↓
Replica 获取并应用
```

所以可以做：

> 主从复制。

第二：

例如：

```text
凌晨2点有全量备份
下午2点误删数据
```

可以：

```text
恢复凌晨2点备份
↓
重放2点之后的binlog
↓
只恢复到误删之前
```

这就是：

> **Point-in-Time Recovery，时间点恢复。**

---

## 11.2 redo 和 binlog 怎么区分？

先不要背太多细节，记职责：

```text
redo log
→ InnoDB
→ 本机崩溃恢复
→ 持久性

binlog
→ MySQL Server
→ 主从复制
→ 时间点恢复
```

可以粗略理解：

```text
redo
→ 我这个 InnoDB 实例崩了以后怎么恢复

binlog
→ 数据库历史上发生过哪些变更
```

---

# 12. 两阶段提交：为什么 redo 和 binlog 必须保持一致？

同一个事务既要有：

```text
redo
```

又要有：

```text
binlog
```

于是有个危险：

如果：

```text
redo 成功
binlog 失败
```

本机恢复以后有这次修改，

但是：

```text
从库 / binlog恢复
```

没有这次修改。

反过来如果：

```text
binlog成功
redo失败
```

从库可能有，

本机却恢复不出来。

所以必须保证：

> **两个日志对同一事务的提交状态一致。**

---

## 12.1 两阶段提交的主线

可以先记：

```text
redo → prepare
↓
写 binlog
↓
redo → commit
```

如果机器在中间崩溃：

### redo 已 prepare，但 binlog 不完整

说明：

```text
事务没有真正完成
```

恢复时：

```text
ROLLBACK
```

### redo 已 prepare，binlog 已完整写入，但 redo commit 还没写

说明：

```text
这个事务本来已经准备完成提交
```

恢复时：

```text
COMMIT
```

所以两阶段提交的核心目的：

> **协调 redo 和 binlog，让本机恢复状态与复制/恢复状态保持一致。**

---

# 13. 一次 UPDATE 到底经历了什么？

现在把前面所有知识串成一条线。

执行：

```sql
BEGIN;

UPDATE account
SET balance = 900
WHERE id = 1;

COMMIT;
```

大致经历：

```text
1. 通过索引找到记录

2. 获取对应锁

3. 生成 undo
   保存回滚和历史版本所需信息

4. 修改 Buffer Pool 中的数据页

5. Page 变成 Dirty Page

6. 生成 redo
   为崩溃恢复准备

7. redo prepare

8. 写 binlog

9. redo commit

10. COMMIT完成

11. 释放锁

12. 脏页之后再找合适时机刷回磁盘
```

这条流程非常值得复习，因为很多 MySQL 面试问题都可以从这里往外展开。

---

# 14. 主从复制：binlog 怎么变成读写分离？

主库：

```text
执行写操作
↓
生成 binlog
```

从库：

```text
获取 binlog
↓
应用这些变更
↓
最终追上主库
```

所以：

```text
Master
↓
binlog
↓
Replica
```

就是主从复制的核心主线。

---

## 14.1 为什么会有主从延迟？

因为不是：

```text
主库提交
=
从库同一瞬间完成
```

而是：

```text
主库产生变更
↓
binlog传输
↓
从库接收
↓
从库应用
```

都需要时间。

如果：

```text
主库产生变更速度
>
从库应用速度
```

延迟会越来越明显。

于是可能短时间出现：

```text
Master：Tom
Replica：Jack
```

---

## 14.2 读写分离为什么会读到旧数据？

用户：

```text
UPDATE nickname='Tom'
→ Master
```

马上刷新：

```text
SELECT
→ Replica
```

如果从库还没同步：

```text
仍然看到 Jack
```

这不是修改丢了，而是：

> 主从复制延迟。

如果业务要求：

> 写完必须马上读到最新值。

可以：

```text
写 → 主库
写后的关键读 → 主库
普通读 → 从库
```

这就是写后读一致性的基本思路。

---

## 14.3 为什么还要主从？

主要三个价值：

```text
1. 读扩展
大量 SELECT 分散到 Replica

2. 高可用
Master 挂掉后可以进行 Failover

3. 数据冗余
存在多份副本
```

但注意：

> **从库不能替代真正的备份。**

因为：

```sql
DELETE FROM user;
```

这种错误操作也可能通过 binlog 同步到从库。

所以真正恢复仍然需要：

```text
备份
+
binlog
```

---

# 15. 面试复习树

如果面试前只有几分钟，可以按这棵树复习：

```text
事务
├─ ACID
│  ├─ Atomicity → undo
│  ├─ Consistency
│  ├─ Isolation → MVCC + 锁
│  └─ Durability → redo
│
├─ 并发问题
│  ├─ 脏读
│  ├─ 不可重复读
│  └─ 幻读
│
├─ 隔离级别
│  ├─ RU
│  ├─ RC
│  ├─ RR
│  └─ Serializable
│
├─ MVCC
│  ├─ undo log
│  ├─ 版本链
│  ├─ Read View
│  └─ RC vs RR
│
├─ 读
│  ├─ 快照读
│  └─ 当前读
│
├─ 锁
│  ├─ Record Lock
│  ├─ Gap Lock
│  ├─ Next-Key Lock
│  └─ Deadlock
│
├─ 持久化
│  ├─ Buffer Pool
│  ├─ Dirty Page
│  ├─ redo log
│  └─ WAL
│
├─ 日志协调
│  ├─ binlog
│  └─ 两阶段提交
│
└─ 主从
   ├─ binlog复制
   ├─ replication lag
   ├─ 读写分离
   └─ failover
```

---

# 16. 本章最终一句话

整章如果最后只留下一个整体模型，可以记：

> **事务先通过 ACID 保证正确性；并发读取主要靠 MVCC 判断该看哪个版本，并发修改主要靠锁协调；undo 负责回到过去，redo 负责宕机后恢复已经完成的修改，binlog 负责把数据库变更复制和重放。**