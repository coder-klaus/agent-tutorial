# 第 11 课：`random` 随机模块

> 来源：[Python 官方文档 / random](https://docs.python.org/zh-cn/3/library/random.html) · [Python-100-Days / Day08～09 列表与随机](https://github.com/jackfrued/Python-100-Days)
> track: python
> 适用对象：第一次系统学习 `random` 模块的初学者
> Python 版本：3.10+（语法与 [官方文档](https://docs.python.org/3/library/random.html) 一致）

---

## 一、从一个问题出发：程序需要「碰运气」

你在第 08 课掷色子时，已经用过这样的代码：

```python
import random

face = random.randrange(1, 7)   # 随机得到 1～6
```

当时重点是**列表**，`random` 只是顺手拿来生成点数。现在我们把镜头对准它——**专门学「怎么在程序里制造随机性」**。

生活中需要随机的场景很多：

| 场景 | 随机做什么 |
|------|------------|
| 掷骰子 / 抽扑克 | 等概率选一个点数或一张牌 |
| 抽奖 / 双色球 | 从一堆候选里抽几个，且**不能重复** |
| 洗牌 | 打乱顺序 |
| 模拟考试 | 随机生成成绩、随机抽题 |

==Python 标准库里的 **`random` 模块**就是干这个的。使用前必须先导入：==

```python
import random
```

---

## 二、什么是「随机」？——先建立一个正确预期

==`random` 生成的是**伪随机数（pseudo-random）**，不是真正的物理随机（==比如放射性衰变）。

可以把它理解成：==计算机内部有一个**很复杂的公式**，每次调用就「算」出一个看起来乱序的数。只要**起点（种子）相同**，算出来的序列就完全一样。==

+ ==默认seed 是 当前时间戳==

```
种子 seed → 内部算法 → 看起来随机的数列
  42    →    ……     → 0.374, 0.951, 0.128, …
```

对初学项目（小游戏、模拟、练习）来说，**完全够用**。  
==若是密码学、金融、安全场景，应使用 `secrets` 模块==，本课不展开。

> **你可以这样自检**：连续运行两次 `random.randint(1, 6)`，结果通常不同——说明它在「碰运气」；但若你设置了相同 `seed`，两次运行结果会一模一样。

---

## 三、生成随机整数

### 3.1 ==`random.randint(a, b)` —— 闭区间==

==返回 **a 到 b 之间（含两端）** 的随机整数==：

```python
import random

dice = random.randint(1, 6)    # 1、2、3、4、5、6 都可能
print(dice)
```

**记忆**：`rand**int**` → 整数；`int` 两端都包含。

### 3.2 ==`random.randrange(start, stop[, step])` —— 左闭右开==

+ ==也是左闭右开的==

==得到的也是整数==

```python
random.randrange(6)          # 0～5（等价 randrange(0, 6)）
random.randrange(1, 7)       # 1～6，掷骰子常用写法
random.randrange(0, 101, 2)  # 0～100 中的偶数
```

| 写法 | 可能结果 |
|------|----------|
| `randint(1, 6)` | 1, 2, 3, 4, 5, **6** |
| `randrange(1, 7)` | 1, 2, 3, 4, 5, **6** |
| `randrange(1, 6)` | 1, 2, 3, 4, **5**（没有 6！） |

> **常见误区**：把 `randrange(1, 6)` 当成 1～6。正确掷骰子是 `randrange(1, 7)` 或 `randint(1, 6)`。

### 3.3 `randint` 和 `randrange` 怎么选？

- 想要 **1～6 闭区间** → `randint(1, 6)` 更直观
- 已经和 `range()` 配合思考（如 `range(1, 7)`）→ `randrange(1, 7)` 更统一

两者在掷骰子场景**等价**，选你读着顺手的即可。

---

## 四、生成随机浮点数

### 4.1 ==`random.random()` —— [0.0, 1.0)==

==返回 **大于等于 0.0、小于 1.0** 的浮点数：==

```python
x = random.random()
print(x)   # 例如 0.37444887175646646
```

### ==4.2 `random.uniform(a, b)` —— [a, b] 闭区间浮点==

```python
height = random.uniform(1.50, 1.90)   # 1.50～1.90 之间的身高
print(f'{height:.2f}')
```

| 函数 | 类型 | 区间 |
|------|------|------|
| `randint(a, b)` | 整数 | 闭区间 [a, b] |
| `randrange(start, stop)` | 整数 | 左闭右开 [start, stop) |
| `random()` | 浮点 | [0.0, 1.0) |
| `uniform(a, b)` | 浮点 | 闭区间 [a, b] |

---

## 五、从序列中随机选取 —— 本课重点

列表学完后，`random` 最高频的用法就是操作**序列**（列表、元组、字符串等）。

### 5.1 ==`random.choice(seq)` —— 随机选 1 个==

+ ==多次choice 抽取到的结果依旧可能相同==

```python
fruits = ['苹果', '香蕉', '橙子']
print(random.choice(fruits))   # 随机一种水果

print(random.choice('Python'))  # 从字符串里随机一个字符，如 'y'
```

- ==序列**不能为空**，否则 `IndexError`==
- ==**可以重复抽到同一个**（有放回）==

### 5.2 ==`random.choices(population, k=1)` —— 可重复抽多个==

+ ==k 默认1==
+ ==有放回抽取，所以k 可以大于列表长度==

```python
# 有放回抽 5 次（同一个人可能中两次）
prizes = ['谢谢参与', '一等奖', '二等奖']
result = random.choices(prizes, k=5)
print(result)
```

可选参数 `weights` 设置权重（了解即可）：

```python
random.choices(['A', 'B'], weights=[9, 1], k=10)  # A 更容易出现
```

### 5.3 ==`random.sample(population, k)` —— 无放回抽 k 个==

```python
red_balls = list(range(1, 34))
picked = random.sample(red_balls, 6)   # 6 个不重复的红球
print(sorted(picked))
```

- ==**不会修改原列表**，返回一个**新列表**==
- ==`k` 不能大于序列长度，否则 `ValueError`==
- 双色球、抽奖去重，优先用这个

### 5.4 有放回 vs 无放回

```
有放回（可重复）          无放回（不重复）
─────────────────        ─────────────────
choice     抽 1 个       sample     抽 k 个
choices    抽 k 个        shuffle    打乱全部
```

```mermaid
flowchart LR
    A["候选池"] --> B{"要不要重复?"}
    B -->|要| C["choice / choices"]
    B -->|不要| D["sample / shuffle"]
```

> **常见误区**：用 `choice` 循环 6 次来模拟双色球，可能抽到重复号码。应使用 `sample(seq, 6)`。

### 5.5 ==`random.shuffle(x)` —— 原地打乱==

```python
cards = ['A', '2', '3', '4', '5']
random.shuffle(cards)   # 直接修改 cards，无返回值
print(cards)            # 顺序已被打乱，如 ['3', 'A', '5', '2', '4']
```

- ==**原地操作**：修改原列表，返回 `None`==
- ==元组、字符串不能 `shuffle`（不可变）；要对它们打乱，用 `sample(x, k=len(x))`==

```python
word = 'Python'
shuffled = random.sample(word, k=len(word))
print(''.join(shuffled))   # 随机排列的字母
```



==choice、shuffle、choices 参数必须是序列==



---

## 六、==设置种子 `random.seed()`==（了解即可）

==让随机结果**可复现**，便于调试：==

```python
import random

random.seed(42)
print([random.randint(1, 6) for _ in range(5)])
# 每次运行，只要 seed 相同，这 5 个数都一样
```

日常写小程序不必设种子；写测试、演示时要固定结果，可以用。

---

## 七、综合案例

### 案例 1：掷色子统计（复习列表）

```python
import random

counters = [0] * 6
for _ in range(6000):
    face = random.randrange(1, 7)
    counters[face - 1] += 1

for i, count in enumerate(counters, start=1):
    print(f'{i} 点出现了 {count} 次')
```

### 案例 2：随机点名

```python
import random

students = ['小明', '小红', '小刚', '小丽', '小华']
lucky = random.choice(students)
print(f'今天回答问题的是：{lucky}')
```

### 案例 3：简易抽奖（无放回）

```python
import random

participants = ['U001', 'U002', 'U003', 'U004', 'U005', 'U006']
winners = random.sample(participants, 3)
print('中奖名单：', winners)
```

### 案例 4：洗牌发牌

```python
import random

suits = ['♠', '♥', '♦', '♣']
ranks = ['A', '2', '3', '4', '5', '6', '7', '8', '9', '10', 'J', 'Q', 'K']
deck = [f'{s}{r}' for s in suits for r in ranks]

random.shuffle(deck)
hand = deck[:5]   # 发 5 张
print('你的手牌：', hand)
```

---

## 知识地图

```
random 模块
├── 导入 import random
├── 概念
│   └── 伪随机数（seed 可复现）
├── 随机数
│   ├── randint(a, b)      整数闭区间
│   ├── randrange(s, e)    整数左闭右开，同 range
│   ├── random()           浮点 [0, 1)
│   └── uniform(a, b)      浮点闭区间
├── 序列操作（重点）
│   ├── choice(seq)        选 1 个，可重复
│   ├── choices(seq, k=n)  选 n 个，可重复
│   ├── sample(seq, k=n)   选 n 个，不重复
│   └── shuffle(list)      原地打乱
└── 了解即可
    ├── seed()
    ├── choices 的 weights
    └── secrets（真随机场景）
```

---

## 要点回顾

1. 使用前先 **`import random`**
2. **`randint(1, 6)`** 和 **`randrange(1, 7)`** 都能表示 1～6，注意 `randrange` 右边界不包含
3. **`choice`** 随机选 1 个；**`sample`** 无放回抽多个；**`shuffle`** 原地打乱
4. 需要**不重复**时用 `sample`，不要用 `choice` 循环碰运气
5. `random` 是**伪随机**，做游戏练习足够；安全场景用 `secrets`

---

> 下一步：完成 `exercises/11-random随机模块练习.md` 中的题目，写完后发给我批改。
