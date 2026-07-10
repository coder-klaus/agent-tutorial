# 附录：Python 虚拟环境与包管理（venv / pip / uv）

> track: python
> 适用对象：学完列表相关章节后，准备安装第三方库（如 `rich`）的初学者
> 整理自课中答疑，已与 [Python 官方打包指南](https://packaging.python.org/guides/installing-using-pip-and-virtual-environments/) 及 [uv 文档](https://docs.astral.sh/uv/pip/environments/) 核对

---

## 一、从一个问题出发：包装到哪了？

执行 `pip install rich` 时，包会被装进**某个 Python 的 `site-packages` 目录**。关键问题是：**到底是哪一个 Python？**

答案取决于你当前终端里，`pip` / `python` 指向谁——而不是「项目里有没有 `.venv` 文件夹」。

```
你输入 pip install rich
        ↓
Shell 在 PATH 里找 pip 可执行文件
        ↓
找到的第一个 pip → 装到它绑定的那个 Python 里
```

---

## 二、全局环境 vs 虚拟环境

### 2.1 全局环境（默认）

- 初次使用 Python、**未创建或未激活**虚拟环境时，`pip` 通常把包装进**系统 / Homebrew 安装的那个 Python** 的全局 `site-packages`
- 常说的「全局」= **该 Python 解释器自己的包目录**，不是「整个电脑共用一套」

### 2.2 虚拟环境（venv）

每个项目推荐单独建一个 `.venv`：

```bash
python -m venv .venv
```

- 使用 Python **标准库** `venv` 模块
- 在项目目录下创建 `.venv/`，内含独立的 `python`、`pip` 和 `site-packages`
- **惯例**是一项目一 `.venv`（最佳实践，不是 pip 的强制规则）

### 2.3 隔离原则

| 特性 | 说明 |
|------|------|
| 各 venv 独立 | 项目 A 的包装在 A 的 `.venv`，项目 B 看不见 |
| 不向上找 | `import` 只在当前环境的 `site-packages` 里找，找不到就 `ModuleNotFoundError` |
| 不借全局 | 默认 venv **不会**自动去全局环境借包（除非创建时用了 `--system-site-packages`，极少用） |

```
项目 A/.venv          项目 B/.venv          系统 Python
┌─────────────┐      ┌─────────────┐      ┌─────────────┐
│ rich ✅     │      │ rich ❌     │      │ rich ✅     │
└─────────────┘      └─────────────┘      └─────────────┘
  激活 A → 能用 rich    激活 B → 报错          没开 venv → 用全局
                        不会借 A 或全局
```

---

## 三、activate：手动切换环境

### 3.1 pip 不会自动找 .venv

**重要：** 项目里虽然有 `.venv`，但**未激活**时，裸敲 `pip` 仍可能装进全局：

```bash
cd learn          # 有 .venv，但没 activate
pip install rich  # ❌ 可能装进全局 Python
```

### 3.2 activate 做了什么

```bash
source .venv/bin/activate   # macOS / Linux
# Windows: .venv\Scripts\activate
```

本质：**把 `.venv/bin` 插入 `PATH` 最前面**，并设置 `VIRTUAL_ENV` 环境变量。

```
activate 前:  pip → /opt/homebrew/.../pip      （全局）
activate 后:  pip → learn/.venv/bin/pip        （项目 venv）
```

激活后，`python` 和 `pip` 都指向当前 venv。

### 3.3 持久化了吗？——磁盘上的 `.venv` vs 终端里的激活

初学者常问：**切换过 `venv` 之后，关机再开，还会不会还在那个环境里？**

答案要拆成两层，别混在一起：

| 东西 | 存哪 | 关终端 / 关机后 |
|------|------|-----------------|
| `.venv/` 目录（解释器、已装的包） | **磁盘** | ✅ 还在，不会丢 |
| `activate` 的效果（改过的 `PATH`、`VIRTUAL_ENV`） | **当前 shell 会话** | ❌ 没了，要重新激活 |

一句话：**包「住」在磁盘上；激活只是给当前终端「戴上眼镜」——眼镜摘了（关终端），人还在，但得重新戴。**

```
磁盘上（持久）                当前终端（临时）
┌──────────────────┐         ┌─────────────────────┐
│ 项目/.venv/      │         │ PATH 被改过         │
│ python / pip /   │  ←───   │ 提示符常有 (.venv)  │
│ 已安装的包       │         │ VIRTUAL_ENV 有值    │
└──────────────────┘         └─────────────────────┘
  关机、换终端都还在            关终端 / 重启就重置
```

因此会出现这种「错觉」：

- 昨天在项目 A 里 `activate` 过，今天新开终端 → **默认又回到系统 Python**（或你 `PATH` 里排在前面的那个）
- 并不是「电脑记住了旧项目的 venv」，而是 **新会话根本还没激活任何 venv**

**注意：** Cursor / VS Code 有时会「记住」工作区选中的解释器，那是**编辑器配置**，不等于系统级持久激活。新开的普通终端仍可能未激活，需要再 `source` 一次，或改用全路径 / `uv`。

自检两句：

```bash
which python          # 现在指向谁？
echo $VIRTUAL_ENV     # 有路径 = 已激活；空 = 未激活
```

### 3.4 三条必记规则

1. **没 activate → 走 PATH 默认**（通常是全局 Python）
2. **每个新终端都要重新 activate**——激活只活在当前会话，不会「记住上次」
3. **不 activate 也能用 venv**：写全路径即可

```bash
.venv/bin/python -m pip install rich
```

---

## 四、pip 与 python -m pip

### 4.1 裸 pip 的问题

`pip` 和 `python` 可能**不是一对**（例如 `pip` 绑 3.14、`python3` 是 3.12）。macOS 上还可能存在 `pip` / `pip3` 混用。

### 4.2 推荐写法

```bash
python -m pip install rich
python -m pip --version   # 确认绑定的是哪个 Python
```

`python -m pip` = **用「这个 python」去执行 pip 模块**，装包目标与解释器一致。

### 4.3 对比表

| 写法 | 谁决定装到哪 |
|------|-------------|
| `pip install` | PATH 里**第一个** `pip` |
| `python -m pip install` | 你写的那个 `python` |
| `.venv/bin/python -m pip install` | 明确指定 venv，无需 activate |

---

## 五、各工具会不会自动切环境

| 工具 | 会不会自动用项目 `.venv` |
|------|-------------------------|
| **裸 `pip`** | ❌ 只看 PATH |
| **`python -m pip`** | 取决于你敲的是哪个 `python` |
| **手动 `activate` 后** | ✅ 当前终端用 venv |
| **PyCharm 终端** | ✅ 通常按项目解释器自动激活 |
| **Cursor 终端** | ❌ 默认不激活，需手动或配置 |
| **`uv`** | ✅ 自动从当前目录向上找 `.venv` |

---

## 六、uv 解决了什么

可以把 `uv` 理解为：**自动找对环境的 pip + 全局缓存**，但不等于「仅仅是自动 `python -m pip`」。

### 6.1 自动发现虚拟环境

从**当前工作目录**开始，向上查找 `.venv`（也认已激活的 `VIRTUAL_ENV`）：

```
uv 查找顺序：
1. 已激活的 VIRTUAL_ENV
2. 当前目录或父目录中的 .venv
3. 找不到 → 提示创建（uv venv），而非悄悄装全局
```

因此在 `learn/` 下可直接：

```bash
uv pip install rich    # 无需 activate
uv add rich            # 项目模式，还更新 pyproject.toml / uv.lock
```

### 6.2 全局缓存（思路类似 pnpm）

| | 传统 pip | uv |
|---|----------|-----|
| 项目隔离 | ✅ 各 venv 独立 | ✅ 各 venv 独立 |
| 磁盘占用 | 每个 venv 各下载一份 | 相同版本从**全局 cache** 硬链接/复用 |
| 类比 | 每项目各拷一份 `node_modules` | 像 **pnpm store + 链接** |

**注意：** 运行时隔离不变，变的只是装包时少重复下载。每个项目的 `.venv` 仍是标准 Python 虚拟环境。

### 6.3 uv 还做什么（pip 不管的）

- 项目依赖管理（`pyproject.toml`、`uv.lock`）
- `uv run script.py` 自动用项目环境运行
- Python 版本管理、更快的依赖解析

---

## 七、知识地图

```mermaid
graph TD
    A[pip install 装到哪?] --> B{环境怎么选的?}

    B --> C[裸 pip / 没 activate]
    B --> D[source activate]
    B --> E[python -m pip]
    B --> F[uv pip / uv add]

    C --> G[PATH 第一个 pip<br/>通常是全局]
    D --> H[.venv/bin 在 PATH 最前]
    E --> I[你指定的那个 python]
    F --> J[自动向上找 .venv<br/>+ 全局 cache]

    H --> K[装进项目 .venv]
    I --> K
    I --> G
    J --> K
```

---

## 八、日常命令速查

### 传统 pip 路线

```bash
# 1. 创建虚拟环境（每个项目一次）
python -m venv .venv

# 2. 激活（每个新终端都要）
source .venv/bin/activate

# 3. 装包（推荐 -m 写法）
python -m pip install rich

# 4. 确认环境
python -m pip --version
which python
```

### 不 activate 的写法

```bash
.venv/bin/python -m pip install rich
```

### uv 路线

```bash
uv venv                  # 创建 .venv（若没有）
uv pip install rich      # 自动找 .venv 并安装
uv add rich              # 项目模式（需 pyproject.toml）
uv run python script.py  # 用项目环境运行
```

---

## 九、要点回顾

1. **没 activate → PATH 默认（全局）**；有 `.venv` 文件夹不等于自动使用
2. **`activate` 本质** = 把 `.venv/bin` 放到 `PATH` 最前面；只作用于**当前 shell 会话**
3. **`.venv` 持久，激活不持久**：包在磁盘上；关终端 / 关机后要重新 `activate`
4. **每个 venv 独立**，`import` 不会向上找全局或其他项目的包
5. **`python -m pip`** 比裸 `pip` 更稳，确保包装进对应的 Python
6. **一项目一 `.venv`** 是惯例和最佳实践，不是 pip 强制规定
7. **`uv`** 自动发现 `.venv`、全局 cache 复用同版本包，思路类似 pnpm，但项目内仍是标准 venv
8. **PyCharm** 通常自动切项目环境；**Cursor** 默认需手动 `activate` 或用 `uv`

---

## 十、常见误区

| 误区 | 正解 |
|------|------|
| 项目里有 `.venv`，`pip` 就会自动用它 | ❌ 必须 `activate` 或写全路径，或用 `uv` |
| 关掉终端再开，还在 venv 里 | ❌ 激活只在当前会话；要重新 `source .venv/bin/activate` |
| 关机后 `.venv` 和包都没了 | ❌ `.venv` 在磁盘上，包还在；丢的只是「激活状态」 |
| 电脑会记住「上次用的是哪个项目的 venv」 | ❌ 新终端默认未激活；看起来像「回到旧环境」，其实是回到系统默认 |
| Cursor 选过解释器 = 终端永久激活 | ⚠️ 那是编辑器工作区设置，普通终端仍可能未激活 |
| venv 缺包会去全局找 | ❌ 直接 `ModuleNotFoundError` |
| `uv` = 自动 `python -m pip`，没别的 | ⚠️ 还包含环境发现、锁文件、缓存等 |

---

> 本附录为答疑整理，可与第 09 课「双色球 + `pip install rich`」对照阅读。
