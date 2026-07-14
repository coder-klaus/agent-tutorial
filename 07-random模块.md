# `random`

`Python` 的随机数是基于算法的伪随机数，不适合密码、令牌、验证码等安全场景；那些场景改用内置库 `secrets`。

`random` 几乎所有函数都建立在底层的 `random.random()` 之上。

`random` 是内置库，使用前需要先导入：

```python
import random
```

---

## 一、随机整数

`randrange` 的参数模式与 `range` 一致：左闭右开。

`randint`：两端都包含，其实是 `randrange(a, b + 1)` 的别名。

```python
import random

random.randrange(10)          # 相当于从 range(10) 里抽，得到 0～9
random.randrange(1, 101)      # 1～100
random.randrange(0, 101, 2)   # 0, 2, 4, …, 100 里抽一个偶数

random.randint(1, 6)          # 掷骰子：1～6，含 6
```

---

## 二、随机浮点数

```python
import random

random.random()          # 0.0 <= x < 1.0
random.uniform(1.5, 3.0) # 大约在 [1.5, 3.0] 上均匀取值
```

---

## 三、随机抽取

### 1. `choice`

1. 抽 1 个
2. 列表为空不能抽，直接 `IndexError`

```python
import random

colors = ['红', '绿', '蓝']
print(random.choice(colors))
```

### 2. `choices`

1. 有放回抽取：可重复地抽 `k` 个，所以 `k` 可以大于 `len`
2. 列表为空且 `k > 0` 时不能抽，直接 `IndexError`
3. 对空列表：`choices([], k=0)` 得到 `[]`（合法，但没有实际意义）

```python
import random

# 默认等概率；k 表示抽几次，结果是列表
print(random.choices(colors, k=5))
# 例如可能出现：['红', '红', '蓝', '绿', '红']——允许重复
```

### 3. `sample`

1. 无放回抽取：不重复地抽 `k` 个
2. `k` 不能超过总体大小，否则 `ValueError`
3. `sample([], k=1)` 会 `ValueError`（列表为空且还要抽）
4. 对空列表：`sample([], k=0)` 得到 `[]`（合法，但没有实际意义）

### 4. `shuffle`

`shuffle`：原地打乱（洗牌）。

1. 没有返回值（返回 `None`），改的是原列表  
   所以参数必须是可变序列；若是不可变序列，用 `sample(x, k=len(x))` 得到打乱后的新列表
2. 空列表可以洗：`shuffle([])` 不报错，列表仍是 `[]`

```py
import random

deck = ['A', '2', '3', '4', '5']

random.shuffle(deck)
print(deck)   # deck 本身被改掉了
```



```py
import random

t = (1, 2, 3, 4) # random.shuffle(t)  # TypeError：元组不能原地改

shuffled = random.sample(t, k=len(t))  # 新列表，顺序被打乱
print(shuffled)  # 例如 [3, 1, 4, 2]
print(t)         # 仍是 (1, 2, 3, 4)
```



---

## 四、`seed`

设置种子，让随机数结果不再随机

不调用 `seed`，或 `seed(None)` 时，默认使用系统提供的随机系统熵，如果没有则会使用当前时间戳作为`seed`

```python
random.seed(42)
print(random.randint(1, 100))
print(random.choice(['a', 'b', 'c']))

random.seed(42)
print(random.randint(1, 100))          # 与上面第一行相同
print(random.choice(['a', 'b', 'c']))  # 与上面第二行相同
```
