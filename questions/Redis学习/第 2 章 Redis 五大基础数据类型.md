

## 快速复习

```text
String
→ 一个整体 Value
→ 缓存、验证码、计数器、TTL

Hash
→ 一个 Key 下多个 field-value
→ 适合字段级读取和修改

List
→ 有位置顺序，可以操作两端
→ 队列、栈、最近记录

Set
→ 元素唯一、无业务顺序
→ 去重、成员判断、交并差集

ZSet
→ member 唯一 + score 排序
→ 排行榜、热度榜、按时间排序
```

这一章最重要的不是命令，而是看到业务需求时能判断：

> **它强调的是整体值、字段、顺序、去重，还是按分数排序？**

---

## 2.1 String：把 Value 当成一个整体

String 是 Redis 最基础的数据类型，可以理解为：

```text
key → value
```

例如验证码：

```text
sms:code:1001 → 9527
```

或者缓存整个用户 JSON：

```text
user:1001
→ {"name":"Tom","age":25}
```

Redis 看待这个 JSON 时，仍然把它当成**一个整体 Value**，并不知道里面的 `name`、`age` 是独立字段。

因此 String 很适合：

```text
整体缓存
验证码
Token
计数器
```

计数是一个经典场景：

```redis
INCR ai:usage:1001
```

例如用户每天最多调用 AI 100 次，可以用一个 String 保存当前调用次数。

String 也经常配合 TTL：

```redis
SET sms:code:1001 9527 EX 300
```

表示验证码 300 秒后过期。

### String 的核心判断

如果业务是：

> “我通常把这个值整体拿出来、整体写回去。”

优先想到 String。

---

## 2.2 Hash：一个对象里的字段可以独立操作

假设用户信息：

```text
name = Tom
age = 25
language = zh-CN
```

如果使用 String，可以把整个对象保存成 JSON。

但如果业务经常：

> 只读取 `age`，或者只修改 `language`

每次都读取整个 JSON 再写回去就不太自然。

Hash 可以表示：

```text
user:1001

name     → Tom
age      → 25
language → zh-CN
```

然后直接：

```redis
HGET user:1001 age
HSET user:1001 age 26
```

所以 Hash 和 String 的核心区别**不是对象数量**，而是 Value 的操作方式：

```text
String
→ Value 是一个整体

Hash
→ Value 内部有多个 field-value
→ field 可以独立操作
```

因此也不能简单背：

> “对象一定使用 Hash。”

如果对象永远都是整体读取，String 存 JSON 完全可以。

### Hash 的核心判断

如果业务是：

> “这是同一个对象的一组字段，而且经常单独修改其中某个字段。”

优先想到 Hash。

---

## 2.3 List：顺序本身有意义

List 最重要的是：

> **元素有位置顺序，而且可以从左右两端操作。**

核心操作：

```text
LPUSH → 左边放
RPUSH → 右边放

LPOP  → 左边取
RPOP  → 右边取
```

如果要求先进先出 FIFO：

```text
一端进入
另一端出去
```

例如：

```redis
RPUSH tasks task-A
RPUSH tasks task-B
RPUSH tasks task-C

LPOP tasks
```

消费顺序：

```text
A → B → C
```

反过来：

```text
LPUSH + RPOP
```

同样可以实现 FIFO。

如果同一端进、同一端出，则可以实现类似 Stack 的 LIFO。

List 还可以取一个范围：

```redis
LRANGE recent:model 0 9
```

所以比较适合：

> 最近 10 次访问记录、简单队列、带先后顺序的数据。

### 阻塞读取

普通 `LPOP`：

```text
没数据
→ 立即返回
```

如果消费者不断轮询，会浪费资源。

所以 Redis 还提供：

```text
BLPOP / BRPOP
```

队列为空时可以等待数据。

但要注意：

> List 能做简单队列，不代表它就是完整可靠的消息队列。

如果消费者 POP 之后马上宕机：

```text
消息已经从 List 删除
但业务还没处理完
```

就可能丢消息。

真正消息队列还要考虑 ACK、重试、消费者组等，后面 Stream 再讲。

### List 的核心判断

如果业务强调：

> **每一次记录都要保留，而且先后位置有意义。**

优先想到 List。

---

## 2.4 Set：重点是“唯一”

Set 和你学过的 Python `set` 非常像：

```python
{"Tom", "Jack", "Bob"}
```

同一个元素添加很多次：

```redis
SADD users 1001
SADD users 1001
SADD users 1001
```

最终仍然只有一个 `1001`。

所以 Set 天然适合：

> **去重。**

例如统计今天使用过 AI 的不同用户：

```text
1001
1002
1001
1003
```

Set 最终只保存：

```text
1001
1002
1003
```

判断某个用户是否存在：

```redis
SISMEMBER ai:users:today 1001
```

Set 还支持集合运算：

```text
交集 → SINTER
并集 → SUNION
差集 → SDIFF
```

例如两个用户的共同好友：

```text
用户 A 好友集合
∩
用户 B 好友集合
```

就可以通过交集得到。

但 Set **没有业务上的顺序保证**。

所以如果你需要知道：

> GPT 是先访问还是 Claude 先访问

Set 就不合适。

### Set 的核心判断

如果业务主要关心：

> **这个元素有没有出现过、是否重复、两个集合有什么关系。**

优先想到 Set。

---

## 2.5 ZSet：唯一 + 排序

ZSet 可以理解成：

> **带 score 的 Set。**

每个元素由：

```text
member + score
```

组成。

例如模型热度榜：

```text
GPT       → 10000
Claude    → 9000
Gemini    → 8000
```

可以设计：

```text
member = model
score  = use_count
```

每调用一次 GPT：

```redis
ZINCRBY ai:model:hot 1 GPT
```

GPT 的 score 增加后，排行榜的位置也会随之变化。

这里一定记住：

> **member 唯一，score 可以重复。**

比如：

```text
Tom  → 100
Jack → 100
```

完全合法。

---

### ZSet 和 List 的“有序”不是一回事

这是很重要的面试点。

List：

> 顺序来自**元素所在的位置和插入顺序**。

ZSet：

> 顺序来自 **score**。

例如：

```text
最近 10 次使用模型
GPT
Claude
GPT
Gemini
```

如果重复记录本身有意义：

> 用 List。

但如果需求是：

> 最近使用过的 10 个**不同模型**

那可以使用 ZSet：

```text
member = model
score = 最近一次使用时间戳
```

GPT 再次使用时，不新增第二个 GPT，而是更新它的 score。

这样同时得到：

> **去重 + 最近排序。**

### ZSet 的核心判断

如果业务要求：

> **元素不能重复，同时还要根据某个数值排序。**

优先想到 ZSet。

---

# 这一章真正要建立的选择思路

不要背：

```text
验证码用 String
用户用 Hash
队列用 List
排行榜用 ZSet
```

应该先看业务强调什么：

```text
整个值一起操作？
→ String

一个对象，要单独修改字段？
→ Hash

每一次记录都要保留，而且有先后？
→ List

只关心元素唯一、是否存在、集合关系？
→ Set

既要求 member 唯一，又要求按照某个指标排序？
→ ZSet
```

例如“最近模型”这个需求，只差一个字，结构都可能完全不同：

```text
最近 10 次使用记录
→ List

最近使用过的 10 个不同模型
→ ZSet

今天使用过哪些不同模型，不关心顺序
→ Set
```

这就是这一章最核心的能力：

> **不是看到场景名称选数据结构，而是拆业务特征以后再选。**

---

## 第 2 章一句话收尾

> **String 处理整体值，Hash 处理字段，List 处理位置顺序，Set 处理唯一性和集合关系，ZSet 在唯一性的基础上用 score 提供排序能力。**

