
## 一、快速复习 / 章节地图

这一章的主线：

```text
SQL 很慢
↓
先不要直接加索引
↓
EXPLAIN 看执行计划
```

重点看 5 个字段：

```text
type
→ 怎么访问数据

possible_keys
→ 理论上可能使用哪些索引

key
→ 实际使用了哪个索引

rows
→ 优化器预计需要检查多少行

Extra
→ 执行过程中还有哪些额外操作
```

`type` 常见：

```text
const
↓
ref
↓
range
↓
index
↓
ALL
```

大致理解：

```text
const
唯一索引等值查找，基本锁定一条

ref
普通非唯一索引等值查找

range
索引范围扫描

index
全索引扫描

ALL
全表扫描
```

`Extra` 高频：

```text
Using index
→ 覆盖索引，不需要回表

Using where
→ 还要继续根据 WHERE 过滤

Using index condition
→ ICP，索引条件下推

Using filesort
→ 不能直接利用索引顺序完成排序，需要额外排序

Using temporary
→ 使用临时表
```

慢 SQL 常见原因：

```text
扫描数据太多
索引没用上
索引选择性差
大量回表
额外排序
临时表
深分页
锁等待 / 系统资源问题
```

ORDER BY 优化：

```text
WHERE A = ?
ORDER BY B

可以考虑：
INDEX(A, B)
```

因为：

```text
A 用来快速定位
B 保证 A 相同区域内有序
```

分页：

```text
page = 第几页
pageSize = 每页几条

offset = (page - 1) × pageSize
```

传统分页：

```sql
LIMIT offset, pageSize
```

深分页问题：

```text
LIMIT 1000000, 20
↓
需要扫描并跳过前面大量记录
↓
越来越慢
```

游标分页：

```text
记录上一页最后一个排序 key
↓
WHERE key > last_key
↓
B+Tree 直接定位
↓
继续取下一页
```

核心区别：

```text
Offset 分页：
记“已经跳过多少条”

Cursor 分页：
记“上一页停在哪个 key”
```

---

# 二、为什么要看 EXPLAIN

当发现一条 SQL 很慢时，不应该第一反应就是：

```text
加索引
```

因为 SQL 慢可能有很多原因：

- 没有索引
    
- 索引没有被使用
    
- 索引选择性太差
    
- 扫描行数过多
    
- 大量回表
    
- ORDER BY 额外排序
    
- GROUP BY 使用临时表
    
- 深分页
    
- 锁等待
    
- 数据库资源压力
    

所以正确思路是：

```text
慢 SQL
↓
先看执行计划
↓
分析到底慢在哪里
↓
再针对性优化
```

常用：

```sql
EXPLAIN
SELECT ...
```

EXPLAIN 展示的是：

> MySQL 优化器计划如何执行这条 SQL。

它本质上是在告诉我们：

> “我准备怎么查。”

---

# 三、EXPLAIN 的 5 个核心字段

第一轮面试不用把所有 EXPLAIN 字段背完。

优先掌握：

```text
type
possible_keys
key
rows
Extra
```

---

# 四、type：访问类型

`type` 表示：

> MySQL 通过什么方式访问这张表的数据。

可以粗略按照：

```text
const
↓
ref
↓
range
↓
index
↓
ALL
```

理解。

注意：

> 这不是绝对性能排名，只是一般情况下访问范围逐渐变大。

---

# 五、const

假设：

```sql
SELECT *
FROM user
WHERE id = 1;
```

`id` 是主键。

因为：

```text
id = 1
```

最多只能找到一条记录。

执行计划可能出现：

```text
type = const
```

`const` 来自：

> constant

可以理解成：

```text
唯一索引
+
等值查询
↓
基本可以唯一确定一条记录
```

常见于：

```text
PRIMARY KEY = 常量
UNIQUE KEY = 常量
```

例如：

```sql
WHERE id = 9527
```

---

# 六、ref

假设：

```sql
INDEX(age)
```

然后：

```sql
SELECT *
FROM user
WHERE age = 20;
```

`age` 是普通非唯一索引。

一个：

```text
age = 20
```

可能对应很多行。

所以不是唯一锁定一条，而是：

```text
通过一个索引值
找到一批匹配记录
```

执行计划常见：

```text
type = ref
```

可以理解为：

> 普通非唯一索引的等值查询。

注意：

> `ref` 并不等价于“普通索引”。

它描述的是：

> 当前 SQL 的访问方式。

---

# 七、range

例如：

```sql
WHERE age > 20;
```

或者：

```sql
WHERE age BETWEEN 20 AND 30;
```

如果利用 `age` 索引，就可能出现：

```text
type = range
```

表示：

> 在 B+Tree 中扫描一个或多个索引范围。

这和前面学习的：

```text
B+Tree 非常适合范围查询
```

直接对应。

---

# 八、index

假设 MySQL 决定：

> 把整个索引从头到尾扫描一遍。

那么可能出现：

```text
type = index
```

它的意思不是简单的：

> “用了索引。”

而是：

> **Full Index Scan，全索引扫描。**

类似：

```text
索引第1页
↓
索引第2页
↓
索引第3页
↓
……
整个索引全部扫描
```

一般来说它可能比完整表扫描轻一些，因为索引通常比完整行更窄。

但它仍然是：

> 大范围扫描。

所以不能看到：

```text
type = index
```

就认为执行计划很好。

---

# 九、ALL

```text
type = ALL
```

表示：

> Full Table Scan，全表扫描。

即：

```text
整张表从头扫到尾
```

如果：

```text
rows 很大
+
type = ALL
```

通常就值得重点关注。

但是不要死背：

> ALL 一定很差。

比如：

```text
一张表只有几十行
```

全表扫描完全没问题。

或者：

```text
查询本来就需要 80% 数据
```

这时使用二级索引然后大量回表，可能反而比直接全表扫描更贵。

---

# 十、possible_keys

假设有：

```sql
INDEX(age)
INDEX(city)
INDEX(age, city)
```

查询：

```sql
SELECT *
FROM user
WHERE age = 20
AND city = 'Taipei';
```

EXPLAIN 中：

```text
possible_keys
```

表示：

> 优化器认为理论上可能用于这条 SQL 的候选索引。

例如可能是：

```text
idx_age
idx_city
idx_age_city
```

也就是说：

> 这些索引都有资格参与竞争。

---

# 十一、key

```text
key
```

表示：

> 优化器最终真正选择了哪个索引。

例如：

```text
possible_keys =
idx_age,
idx_city,
idx_age_city

key =
idx_age_city
```

说明：

```text
三个都可能用
↓
优化器经过成本估算
↓
最终选择联合索引
```

所以：

```text
possible_keys
= 候选人

key
= 最终录取的人
```

这是很好记的方式。

---

# 十二、为什么 possible_keys 有索引，但 key 可能是 NULL

例如：

```sql
INDEX(age)
```

查询：

```sql
WHERE age > 0;
```

假设：

```text
99% 的人 age 都 > 0
```

理论上 `age` 索引确实可以使用：

```text
possible_keys = idx_age
```

但是如果走二级索引：

```text
扫描大量二级索引
↓
拿到大量主键
↓
大量回表
```

成本可能很高。

优化器可能觉得：

```text
直接全表扫描
反而便宜
```

于是：

```text
possible_keys = idx_age
key = NULL
type = ALL
```

这说明：

> 有索引 ≠ 优化器一定使用索引。

---

# 十三、rows

假设：

```text
rows = 50000
```

这不表示：

> 最终一定返回 50000 行。

而表示：

> **优化器预计执行这条 SQL 大约需要检查这么多行。**

例如：

```sql
SELECT *
FROM user
WHERE age = 20
AND city = 'Taipei';
```

如果：

```text
key = idx_age
rows = 50000
```

可能表示：

```text
先找到约 50000 个 age=20
↓
再判断 city 是否是 Taipei
↓
最后可能只返回 3000 行
```

所以：

```text
rows
≠
最终结果行数
```

而是：

```text
预计需要检查的数据量
```

---

# 十四、rows 为什么只是估算值

优化器必须在 SQL 真正执行之前就决定：

> 用哪个索引？

所以它不能提前知道精确结果。

只能根据：

- 索引统计信息
    
- 数据分布
    
- 基数
    
- 选择性
    

估算。

因此：

```text
统计信息不准确
↓
rows 估算不准确
↓
成本估算不准确
↓
可能选到不够理想的执行计划
```

这也是为什么有时会感觉：

> MySQL “选错索引”。

---

# 十五、Extra

`Extra` 可以直接理解成：

> **额外信息 / 附加信息**

也就是：

> 这条 SQL 除了基本查询之外，还发生了什么？

第一轮重点掌握：

```text
Using index
Using where
Using index condition
Using filesort
Using temporary
```

---

# 十六、Using index

这是一个非常容易误解的字段。

```text
Using index
```

并不是简单说：

> “使用了索引。”

它通常意味着：

> **使用了覆盖索引，不需要回表。**

例如：

```sql
INDEX(age)

SELECT id, age
FROM user
WHERE age = 20;
```

二级索引叶子节点本身就有：

```text
age + 主键 id
```

而 SQL 只需要：

```text
id
age
```

所以：

```text
二级索引已经包含全部所需字段
↓
直接返回
↓
不需要回聚簇索引
```

因此：

```text
Extra = Using index
```

---

# 十七、Using where

```text
Using where
```

表示：

> 拿到候选记录之后，还需要根据 WHERE 条件进一步过滤。

例如：

```sql
INDEX(age)

WHERE age = 20
AND city = 'Taipei'
```

如果只使用：

```text
idx_age
```

那么可能先得到：

```text
所有 age=20
```

再继续判断：

```text
city='Taipei'
```

这时可能看到：

```text
Using where
```

它非常常见，并不意味着 SQL 一定有问题。

---

# 十八、Using index condition

这个对应：

> ICP，Index Condition Pushdown，索引条件下推。

例如：

```sql
INDEX(a,b,c)

WHERE a = 1
AND c = 3
```

前面学习过：

```text
a 可以帮助确定索引扫描范围

但是缺失 b
↓
c 不能继续缩小 B+Tree 的扫描边界
```

但 `c` 本身存在于索引里。

所以 MySQL 可以：

```text
先扫描 a=1 的索引区域
↓
直接在索引层判断 c=3
↓
不满足的先过滤
↓
满足的再回表
```

这样可以减少：

> 不必要的回表。

Extra 中可能出现：

```text
Using index condition
```

---

# 十九、Using filesort

这个名字比较容易误解。

它并不一定表示：

> 一定在磁盘文件里排序。

真正要理解的是：

> **MySQL 无法直接利用索引本身的顺序满足 ORDER BY，因此需要额外排序。**

例如：

```sql
INDEX(user_id)

SELECT *
FROM orders
WHERE user_id = 9527
ORDER BY create_time DESC;
```

`user_id` 索引只能保证：

```text
按照 user_id 有序
```

它不能保证：

```text
同一个 user_id 下面的 create_time 有序
```

所以可能需要：

```text
先找到 user_id=9527
↓
拿到很多订单
↓
再按照 create_time 排序
```

于是：

```text
Extra = Using filesort
```

---

# 二十、Using temporary

```text
Using temporary
```

表示：

> MySQL 执行过程中使用了临时表。

常见于某些：

- GROUP BY
    
- DISTINCT
    
- 排序
    
- 复杂聚合
    
- 某些连接操作
    

如果数据量非常大：

```text
临时表
+
额外排序
```

就可能明显增加执行成本。

所以：

```text
Using temporary
```

属于 SQL 优化时需要关注的信号。

---

# 二十一、一个完整 EXPLAIN 示例

假设：

```sql
INDEX(age)
```

SQL：

```sql
EXPLAIN
SELECT id, age
FROM user
WHERE age = 20;
```

结果：

```text
type = ref
possible_keys = idx_age
key = idx_age
rows = 10000
Extra = Using index
```

可以这样解释：

```text
type = ref
```

表示：

> 使用普通非唯一索引进行等值查询，`age=20` 可能命中多行。

```text
possible_keys = idx_age
```

表示：

> idx_age 是候选索引。

```text
key = idx_age
```

表示：

> 优化器最终真正使用 idx_age。

```text
rows = 10000
```

表示：

> 优化器预计需要检查大约 10000 条索引记录。

```text
Using index
```

表示：

> 查询需要的 id 和 age 都已经存在于二级索引中，所以不需要回表。

---

# 二十二、慢 SQL 的排查顺序

面试中如果问：

> 一条 SQL 很慢，你怎么排查？

不要只说：

> 看索引。

可以按照：

```text
1. 定位慢 SQL
↓
2. EXPLAIN 看执行计划
↓
3. 看 type
↓
4. 看 key
↓
5. 看 rows
↓
6. 看 Extra
↓
7. 判断具体瓶颈
↓
8. 针对性优化
```

具体重点：

```text
type 是否是 ALL？

有没有走预期索引？

rows 是否非常大？

是否大量回表？

有没有 Using filesort？

有没有 Using temporary？

是不是深分页？
```

如果 SQL 层面没明显问题，再继续看：

```text
锁等待
高并发
磁盘 I/O
Buffer Pool
CPU
数据库资源
```

---

# 二十三、慢查询日志

如果线上系统有很多 SQL，不知道到底是哪条 SQL 慢，可以使用：

> Slow Query Log，慢查询日志。

作用：

```text
记录执行时间超过指定阈值的 SQL
```

大致流程：

```text
系统接口很慢
↓
查看慢查询日志
↓
找到慢 SQL
↓
EXPLAIN
↓
分析执行计划
```

面试第一轮知道这个流程即可。

---

# 二十四、ORDER BY 为什么可以利用联合索引

假设：

```sql
INDEX(user_id, create_time)
```

联合索引内部：

```text
先按 user_id 排序

user_id 相同
↓
按 create_time 排序
```

所以：

```sql
SELECT *
FROM orders
WHERE user_id = 9527
ORDER BY create_time DESC;
```

先定位：

```text
user_id = 9527
```

之后，这一段里面：

```text
create_time 本身已经有序
```

因此 MySQL 可以：

```text
直接按照索引顺序扫描
```

或者：

```text
反向扫描
```

来满足：

```sql
ORDER BY create_time DESC
```

从而避免额外排序。

---

# 二十五、联合索引和覆盖索引不要混淆

这是很容易答混的地方。

例如：

```sql
INDEX(user_id, create_time)
```

查询：

```sql
SELECT *
FROM orders
WHERE user_id = 9527
ORDER BY create_time DESC;
```

联合索引可能帮助：

```text
避免 filesort
```

但是：

```text
SELECT *
```

需要完整订单数据。

而二级索引里通常只有：

```text
user_id
create_time
主键 id
```

没有：

```text
amount
status
address
...
```

所以仍然可能：

```text
回表
```

因此：

```text
利用联合索引顺序
≠
覆盖索引
```

前者主要解决：

> 排序。

后者主要解决：

> 回表。

---

# 二十六、什么时候同时做到“不排序 + 不回表”

假设：

```sql
INDEX(user_id, create_time)
```

SQL：

```sql
SELECT id, user_id, create_time
FROM orders
WHERE user_id = 9527
ORDER BY create_time DESC;
```

索引本身拥有：

```text
user_id
create_time
主键 id
```

因此可能同时做到：

```text
利用索引顺序
↓
避免 filesort

+

查询字段都在索引里
↓
覆盖索引
↓
不回表
```

这就是非常理想的执行方式。

---

# 二十七、ORDER BY 不匹配索引时为什么需要 filesort

还是：

```sql
INDEX(user_id, create_time)
```

如果查询：

```sql
WHERE user_id = 9527
ORDER BY amount DESC;
```

索引保证的是：

```text
user_id
↓
create_time
```

但没有保证：

```text
amount
```

有序。

因此在：

```text
user_id=9527
```

这一段记录中：

```text
amount 可能完全乱序
```

所以：

```text
先查数据
↓
再按照 amount 排序
↓
Using filesort
```

---

# 二十八、联合索引设计和 ORDER BY

以后看到：

```sql
WHERE A = ?
ORDER BY B
```

可以考虑：

```sql
INDEX(A, B)
```

逻辑：

```text
A
↓
缩小查询范围

B
↓
让 A 相同区域内部按照 B 有序
```

但是是否真的应该这样建索引，还要看：

- 查询频率
    
- 数据选择性
    
- 是否有其他条件
    
- 索引数量
    
- 写入成本
    

不能机械地每个 SQL 都建一个索引。

---

# 二十九、什么叫分页

数据库里可能有：

```text
100 万条订单
```

前端不可能一次展示 100 万条。

所以通常：

```text
一次只展示 10 / 20 / 50 条
```

例如：

```text
第1页：1~20
第2页：21~40
第3页：41~60
```

这就是：

> Pagination，分页。

分页不是：

> 数据库物理上把表切成很多页。

而是：

> 查询时，每次只返回结果集中的一小段。

---

# 三十、page、pageSize、offset

分页通常有：

```text
page
→ 第几页

pageSize
→ 每页多少条
```

需要计算：

```text
offset = (page - 1) × pageSize
```

比如：

```text
page = 5
pageSize = 20
```

那么：

```text
offset = (5 - 1) × 20
       = 80
```

SQL：

```sql
SELECT *
FROM orders
ORDER BY id
LIMIT 80, 20;
```

意思：

```text
跳过前80条
↓
再拿20条
```

返回：

```text
第81~100条
```

---

# 三十一、为什么分页通常要 ORDER BY

例如：

```sql
SELECT *
FROM orders
LIMIT 20, 10;
```

只告诉数据库：

> 跳过 20 条，取 10 条。

但没有明确：

> 哪些记录算第 1 条、第 2 条？

所以业务分页通常需要稳定排序，例如：

```sql
ORDER BY id
```

或者：

```sql
ORDER BY create_time DESC
```

例如：

```text
订单列表
↓
最新订单排最前面
```

那么：

```sql
ORDER BY create_time DESC
LIMIT 0, 20
```

就是第一页。

---

# 三十二、为什么要分页，而不是全部查询

如果：

```text
数据库 100 万条
前端只需要看 20 条
```

却执行：

```sql
SELECT * FROM orders;
```

可能导致：

```text
数据库读取大量数据
↓
网络传输大量数据
↓
后端内存占用高
↓
接口变慢
↓
前端也无法一次渲染
```

所以分页本质上是：

> 只取当前真正需要的数据。

---

# 三十三、什么是深分页

普通分页：

```sql
LIMIT 20, 20
```

问题不大。

但是：

```sql
LIMIT 1000000, 20
```

意味着：

```text
前面先处理 100 万条
↓
把它们跳过
↓
最后只取20条
```

为了：

```text
20条结果
```

却处理：

```text
100万+
```

条记录。

这就是：

> **深分页问题。**

随着：

```text
offset 越来越大
```

执行成本通常也越来越高。

---

# 三十四、为什么 B+Tree 不能直接找到“第 100 万条”

这是理解深分页的关键。

B+Tree 能很好回答：

```text
id = 9527 在哪里？
```

因为：

```text
9527 是索引 key
```

但是：

```text
查询结果中的第 1000000 条在哪里？
```

不是一个 key。

普通 B+Tree 并没有维护：

```text
第1条在哪
第2条在哪
第1000000条在哪
```

这样的排名信息。

所以：

```sql
LIMIT 1000000, 20
```

不能自动：

```text
跳到第100万条
```

而通常要从当前查询范围前面开始逐步扫描并跳过。

---

# 三十五、offset 和 id 完全不是一个概念

假设主键：

```text
1
3
8
10
15
21
30
```

那么：

```text
第3条记录
```

是：

```text
id = 8
```

不是：

```text
id = 3
```

所以：

```sql
LIMIT 3, 3
```

里面的：

```text
3
```

表示：

> 跳过 3 条。

不是：

> id = 3。

这也是为什么：

```sql
LIMIT 1000000,20
```

不能直接改成：

```sql
WHERE id > 1000000
LIMIT 20
```

两者语义完全不同。

---

# 三十六、什么是游标分页

游标分页换了一种思想。

Offset 分页说：

> 给我“第 N 条之后”的数据。

Cursor 分页说：

> 我上次看到这里了，从这里继续。

假设第一页：

```sql
SELECT *
FROM orders
ORDER BY id
LIMIT 20;
```

最后一条：

```text
id = 37
```

客户端记录：

```text
last_id = 37
```

下一页：

```sql
SELECT *
FROM orders
WHERE id > 37
ORDER BY id
LIMIT 20;
```

此时：

```text
37
```

不是页码。

不是 offset。

而是：

> 上一页最后一条真实记录的索引 key。

---

# 三十七、游标分页为什么快

Offset：

```sql
LIMIT 1000000,20
```

大致：

```text
从查询范围开始
↓
扫描并跳过100万条
↓
取20条
```

游标：

```sql
WHERE id > :last_id
ORDER BY id
LIMIT 20
```

大致：

```text
根据 last_id
↓
利用 B+Tree 快速定位
↓
顺着叶子节点往后扫描
↓
取20条
```

所以核心收益：

> 减少无意义的大量扫描与丢弃。

---

# 三十八、为什么必须使用上一页最后一条真实 id

不能这样：

```text
我要第100万条
↓
直接使用 id=1000000
```

因为：

```text
id
```

可能有空洞。

例如：

```text
1
2
5
100
999
1000000
```

`id=1000000`：

```text
只是第6条
```

完全不是第100万条。

所以游标分页必须知道：

> 上一页最后一条真实数据的排序 key。

---

# 三十九、Offset 分页和 Cursor 分页的核心区别

可以这样记：

```text
Offset 分页：

我已经看过多少条？

↓
LIMIT offset, size
```

Cursor 分页：

```text
我上一次看到哪里？

↓
WHERE key > last_key
LIMIT size
```

一句话：

> Offset 依赖“位置”，Cursor 依赖“值”。

---

# 四十、如果不是按照 id 排序怎么办

例如：

```sql
ORDER BY create_time
```

那么游标就不能只记：

```text
id
```

而应该记录：

```text
create_time
```

但是如果很多记录：

```text
create_time 相同
```

排序可能不唯一。

所以实际系统常见：

```sql
ORDER BY create_time, id
```

游标记录：

```text
(create_time, id)
```

这样可以构造稳定唯一排序。

第一轮面试知道这个思路即可。

---

# 四十一、游标分页的一个额外优势

假设 Offset 分页：

第一页得到：

```text
1
3
8
```

此时前面新插入：

```text
2
```

数据变成：

```text
1
2
3
8
10
15
```

第二页如果继续：

```sql
LIMIT 3,3
```

跳过前三条：

```text
1
2
3
```

可能又从：

```text
8
```

开始。

而第一页已经看过：

```text
8
```

于是出现：

> 重复数据。

如果使用：

```text
last_id = 8
```

下一页：

```sql
WHERE id > 8
```

仍然从：

```text
10
```

继续。

所以游标分页在数据不断变化时通常也更加稳定。

---

# 四十二、本章面试题

这一章至少应该会回答：

1. 什么是 EXPLAIN？
    
2. EXPLAIN 主要看哪些字段？
    
3. `type` 有哪些常见访问类型？
    
4. `const` 是什么意思？
    
5. `ref` 是什么意思？
    
6. `range` 是什么意思？
    
7. `index` 和 `ALL` 有什么区别？
    
8. `possible_keys` 和 `key` 有什么区别？
    
9. 为什么 possible_keys 有值但 key 可能为 NULL？
    
10. `rows` 是最终返回行数吗？
    
11. `Using index` 是什么意思？
    
12. `Using filesort` 是什么意思？
    
13. `Using temporary` 是什么意思？
    
14. 什么是 ICP？
    
15. 一条 SQL 很慢应该怎么排查？
    
16. 为什么有索引 MySQL 也可能不用？
    
17. `WHERE A=? ORDER BY B` 为什么可以考虑 `(A,B)` 联合索引？
    
18. 利用索引排序和覆盖索引有什么区别？
    
19. 什么是分页？
    
20. `page`、`pageSize`、`offset` 分别是什么？
    
21. `LIMIT 80,20` 是什么意思？
    
22. 什么是深分页？
    
23. 为什么 offset 很大时越来越慢？
    
24. B+Tree 为什么不能直接找到“第 N 条”？
    
25. offset 和主键 id 有什么区别？
    
26. 什么是游标分页？
    
27. 游标分页为什么比深 offset 分页快？
    
28. 为什么游标必须使用上一页最后一条真实 key？
    
29. Cursor 分页和 Offset 分页的核心区别是什么？
    

---

# 四十三、本章最终主线

如果以后忘了，只看这里：

```text
SQL 很慢
↓
EXPLAIN

type
→ 怎么访问

possible_keys
→ 哪些索引可能用

key
→ 实际用了谁

rows
→ 预计扫描多少

Extra
→ 有没有额外操作
```

然后重点找：

```text
ALL
大量 rows
大量回表
Using filesort
Using temporary
深分页
```

排序优化：

```text
WHERE A = ?
ORDER BY B

↓
考虑 INDEX(A,B)
```

分页：

```text
page + pageSize
↓
offset = (page-1) × pageSize
↓
LIMIT offset, pageSize
```

深分页：

```text
offset 太大
↓
前面大量数据必须被扫描并跳过
↓
越来越慢
```

游标分页：

```text
上一页最后一个真实排序 key
↓
WHERE key > last_key
↓
B+Tree 快速定位
↓
继续向后取数据
```

最终记一句：

> **EXPLAIN 是用来理解 SQL 怎么执行；索引优化的核心是减少扫描、减少回表、减少额外排序；分页优化的核心是避免为了取少量数据而跳过海量记录。**