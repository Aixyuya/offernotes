
## 0. 快速复习 / 目录树

这一部分不用深挖原理，重点是：

> **看得懂、知道区别、面试能回答。**

```text
SQL 高频语法
├─ 字段值
│  ├─ CHAR vs VARCHAR
│  └─ NULL vs ''
│
├─ 统计
│  └─ COUNT(*) / COUNT(1) / COUNT(column)
│
├─ 单表查询
│  ├─ WHERE
│  ├─ GROUP BY
│  └─ HAVING
│
└─ 多表查询
   ├─ INNER JOIN
   ├─ LEFT JOIN
   └─ ON vs WHERE
```

查询时可以先形成一条直觉：

```text
原始数据
↓
WHERE
先筛行
↓
GROUP BY
再分组
↓
COUNT / SUM / AVG
做聚合
↓
HAVING
筛分组结果
↓
JOIN 时再考虑表之间如何匹配
```

---

# 1. CHAR 和 VARCHAR：字符串怎么存？

## 1.1 核心区别

```text
CHAR
→ 定长

VARCHAR
→ 变长
```

例如：

```sql
CHAR(50)
VARCHAR(50)
```

对于 `VARCHAR(50)`：

> 最多 50 个字符，实际存多少主要按实际长度占空间。

而 `CHAR(50)`：

> 按固定长度设计。

---

## 1.2 怎么选？

如果数据长度比较固定，例如某些固定编码：

```text
CHAR
```

更合适。

如果长度变化明显，例如：

```text
昵称
地址
标题
描述
```

一般：

```text
VARCHAR
```

更合适。

例如用户昵称：

```text
最长50
大多数只有5~15个字符
```

通常选：

```sql
VARCHAR(50)
```

一句话：

> **长度固定考虑 CHAR，长度变化大一般用 VARCHAR。**

---

# 2. NULL 和空字符串不是一回事

## 2.1 语义不同

```text
NULL
→ 未知 / 缺失 / 没有值

''
→ 有值，只不过字符串长度为0
```

例如：

```text
signature = NULL
```

可以表示：

> 用户从未设置过签名。

而：

```text
signature = ''
```

可以表示：

> 用户设置过，但主动清空。

所以：

```text
NULL ≠ ''
```

---

## 2.2 NULL 怎么判断？

不能写：

```sql
WHERE name = NULL;
```

应该写：

```sql
WHERE name IS NULL;
```

判断不为空：

```sql
WHERE name IS NOT NULL;
```

直接记：

```text
= NULL       ❌
IS NULL      ✅

!= NULL      ❌
IS NOT NULL  ✅
```

原因是 SQL 中：

```text
NULL
```

表示未知值。

普通：

```text
value = NULL
```

结果不是 `TRUE`，而是 `UNKNOWN`。

---

# 3. COUNT：到底统计什么？

先记最重要的区别：

```text
COUNT(*)
→ 统计行数

COUNT(1)
→ 统计行数

COUNT(column)
→ 只统计 column 不为 NULL 的行
```

例如：

```text
id   email
1    a@x.com
2    NULL
3    b@x.com
4    NULL
```

结果：

```text
COUNT(*)     = 4
COUNT(1)     = 4
COUNT(email) = 2
```

---

## 3.1 COUNT(*) 和 COUNT(1) 谁快？

面试不要再背：

> COUNT(1) 一定比 COUNT(*) 快。

现代 MySQL/InnoDB 下：

```text
COUNT(*)
和
COUNT(1)
```

通常都会被很好地优化，实际差异一般不是重点。

如果需求就是：

> 统计行数

直接：

```sql
SELECT COUNT(*)
FROM user;
```

语义最清楚。

---

## 3.2 为什么 InnoDB 不直接保存一个固定总行数？

因为 InnoDB 有：

```text
事务
+
MVCC
```

不同事务的快照下：

```text
能看到的行数可能不同
```

所以不能简单维护一个：

```text
所有事务都绝对正确的全局行数
```

---

# 4. WHERE、GROUP BY、HAVING：一条查询怎么走？

这三个不要分开背，直接按顺序理解。

假设需求：

> 找出年龄大于 18 岁的用户中，每个城市人数超过 100 的城市。

SQL：

```sql
SELECT city, COUNT(*)
FROM user
WHERE age > 18
GROUP BY city
HAVING COUNT(*) > 100;
```

执行逻辑：

```text
user原始数据
↓
WHERE age > 18
留下年龄大于18岁的用户
↓
GROUP BY city
按照城市分组
↓
COUNT(*)
统计每个城市人数
↓
HAVING COUNT(*) > 100
留下人数超过100的城市
```

---

## 4.1 WHERE

作用：

> **分组前过滤原始行。**

例如：

```sql
WHERE age > 18
```

是在决定：

> 哪些用户有资格参与后面的统计。

---

## 4.2 GROUP BY

作用：

> 按某个字段把记录分组。

例如：

```sql
GROUP BY city
```

得到：

```text
Taipei 一组
Shanghai 一组
Beijing 一组
```

然后才能对每一组做：

```text
COUNT
SUM
AVG
MAX
MIN
```

---

## 4.3 HAVING

作用：

> **分组完成以后，再过滤组。**

例如：

```sql
HAVING COUNT(*) > 100
```

表示：

> 只保留人数超过100的城市。

所以一句话：

```text
WHERE
→ 筛行

HAVING
→ 筛组
```

---

# 5. JOIN：两张表为什么可以连起来？

假设：

用户表：

```text
user

id   name
1    Tom
2    Jack
3    Alice
```

订单表：

```text
orders

id    user_id   amount
101   1         100
102   1         200
103   2         300
```

关系：

```text
user.id
   =
orders.user_id
```

查询：

```sql
SELECT u.name, o.amount
FROM user u
JOIN orders o
ON u.id = o.user_id;
```

本质就是：

> 根据关联字段，把两张表中属于同一业务对象的数据拼起来。

---

# 6. INNER JOIN：两边都匹配才保留

执行：

```sql
SELECT u.name, o.amount
FROM user u
INNER JOIN orders o
ON u.id = o.user_id;
```

结果：

```text
Tom    100
Tom    200
Jack   300
```

Alice 为什么没有？

因为：

```text
user.id = 3
```

在 orders 中：

```text
没有 user_id = 3
```

所以匹配失败。

因此：

> **INNER JOIN 只保留左右两边都能匹配的数据。**

---

# 7. LEFT JOIN：左表一定保留

如果需求：

> 所有用户都必须显示，即使没有订单。

使用：

```sql
SELECT u.name, o.amount
FROM user u
LEFT JOIN orders o
ON u.id = o.user_id;
```

结果：

```text
Tom      100
Tom      200
Jack     300
Alice    NULL
```

Alice 没有订单，但仍然存在。

因为：

> **LEFT JOIN 保证左表全部保留，右表匹配不到就补 NULL。**

所以可以记：

```text
INNER JOIN
→ 两边都要有

LEFT JOIN
→ 左边一定有
→ 右边没有就 NULL
```

`RIGHT JOIN` 则反过来保证右表，但实际工程里很多场景直接调换左右表写成 `LEFT JOIN`。

---

# 8. LEFT JOIN 中 ON 和 WHERE 为什么要特别注意？

这是 JOIN 里比较容易踩坑的一点。

假设需求：

> 查询所有用户，以及他们的“已支付订单”；即使用户没有已支付订单，也必须显示。

正确思路：

```sql
SELECT u.name, o.amount
FROM user u
LEFT JOIN orders o
ON u.id = o.user_id
AND o.status = 'paid';
```

这里：

```text
o.status = 'paid'
```

表示：

> 右表只有已支付订单参与匹配。

如果某用户没有：

```text
paid订单
```

仍然会：

```text
Alice   NULL
```

因为 LEFT JOIN 要保留左表。

---

如果写成：

```sql
SELECT u.name, o.amount
FROM user u
LEFT JOIN orders o
ON u.id = o.user_id
WHERE o.status = 'paid';
```

没有订单的 Alice JOIN 后：

```text
Alice   NULL
```

但进入 WHERE：

```text
NULL = 'paid'
```

不是 `TRUE`。

所以 Alice 被过滤掉。

因此记：

```text
ON
→ 决定两张表怎么匹配

WHERE
→ JOIN完成以后，再过滤最终结果
```

尤其是在：

```text
LEFT JOIN
```

中要特别注意。

---

# 9. 这一部分最终只记这些

```text
CHAR
→ 定长

VARCHAR
→ 变长
```

```text
NULL
→ 未知 / 缺失

''
→ 空字符串
```

```text
COUNT(*)
COUNT(1)
→ 行数

COUNT(column)
→ 非NULL数量
```

```text
WHERE
→ 分组前筛行

GROUP BY
→ 分组

HAVING
→ 分组后筛组
```

```text
INNER JOIN
→ 两边匹配才保留

LEFT JOIN
→ 左表全部保留
```

```text
ON
→ 控制怎么匹配

WHERE
→ 对JOIN后的结果再次过滤
```

---

# 10. 面试时至少能回答

```text
CHAR 和 VARCHAR 有什么区别？
NULL 和 '' 有什么区别？
为什么 NULL 不能用 = 判断？
COUNT(*)、COUNT(1)、COUNT(column) 有什么区别？
WHERE 和 HAVING 有什么区别？
GROUP BY 是干什么的？
INNER JOIN 和 LEFT JOIN 有什么区别？
LEFT JOIN 中条件写 ON 和 WHERE 有什么区别？
```

这一部分不需要像 MVCC 一样深挖。

目标就是：

> **语法看得懂，区别说得出，简单 SQL 能理解。**