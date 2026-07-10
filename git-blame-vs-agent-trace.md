# `git blame` 与 `Agent Trace` 对照说明

> 整理自内部讨论；规范状态以官方为准（`Agent Trace` 当前为 RFC v0.1.0，2026-01）。
>
> 参考：[agent-trace.dev](https://agent-trace.dev) · [cursor/agent-trace](https://github.com/cursor/agent-trace)

---

## 一句话对比

| | `git blame` | `Agent Trace` |
|--|-------------|---------------|
| **回答的问题** | 这行代码**最后是谁改的**（哪个 commit、哪个作者） | 这行代码**本质上是人写还是 AI 写的** |
| **性质** | Git 原生能力 | 开放数据规范（JSON），非产品 |
| **粒度** | 行 → commit → author | 文件 + 行范围 → 贡献者类型 / 模型 / 对话 |
| **存储** | 天然在 Git 历史里 | 规范不强制；可为本地文件、git notes、数据库等 |
| **谁读写** | Git 自己算 | 任何合规工具可读写（厂商中立） |
| **成熟度** | 长期稳定 | RFC 阶段 |

---

## `git blame`：责任人

`git blame` 根据仓库历史**实时计算**：某一行在当前版本中，最后一次被改动时对应的 commit 与作者。

```
第 42 行 → commit abc123 → 作者 Klaus
```

它**不区分** Klaus 是亲手写的，还是让 AI 生成后自己提交的。

---

## `Agent Trace`：创作来源

`Agent Trace` 是 Cursor 于 2026 年 1 月发布的开放规范，用 JSON 记录代码归属（attribution），补充 `git blame` 无法表达的一层信息。

### 贡献者类型

| 类型 | 含义 |
|------|------|
| `human` | 人直接编写 |
| `ai` | AI 生成 |
| `mixed` | 人改 AI，或 AI 改人 |
| `unknown` | 来源不明 |

### Trace Record 示例（核心字段）

```json
{
  "version": "0.1.0",
  "id": "550e8400-e29b-41d4-a716-446655440000",
  "timestamp": "2026-01-23T14:30:00Z",
  "vcs": {
    "type": "git",
    "revision": "a1b2c3d4e5f6a7b8c9d0e1f2a3b4c5d6e7f8a9b0"
  },
  "tool": { "name": "cursor", "version": "2.4.0" },
  "files": [
    {
      "path": "src/utils/parser.ts",
      "conversations": [
        {
          "url": "https://api.cursor.com/v1/conversations/12345",
          "contributor": {
            "type": "ai",
            "model_id": "anthropic/claude-opus-4-5-20251101"
          },
          "ranges": [
            { "start_line": 42, "end_line": 67 }
          ]
        }
      ]
    }
  ]
}
```

要点：

- 格式是 **JSON**，开放、厂商中立，不绑定 Cursor
- 粒度是 **文件 + 行范围**，不是「整次提交是 AI 还是人」
- 可关联 **模型 ID** 与 **对话 URL**
- **存储位置由实现决定**，规范不强制必须 commit 进仓库

---

## 两者如何配合

查某行代码的完整故事时，规范建议的流程是：

```
1. git blame  → 找到最后改动该行的 revision（commit）
2. Agent Trace → 查该 revision 对应的 Trace Record
3. 在 files[].conversations[].ranges 中定位该行
4. 读取 contributor.type（human / ai / mixed / unknown）
```

示意：

```
某次 commit (abc123)
├── git blame
│   └── 第 42 行 → 作者: Klaus
│
└── Agent Trace (JSON)
    └── src/utils.ts · 第 42–67 行
        ├── type: ai
        ├── model_id: anthropic/claude-opus-4-5-…
        └── conversation URL → 当时那次对话
```

可记为：

> **`git blame` 管「责任人」，`Agent Trace` 管「创作来源」。**

---

## 易混淆概念（本仓库）

本仓库里的 **Git trace**（Issue 抽屉中的分支 / commit 链接，见 `issue-git-trace`）与 Cursor 的 **`Agent Trace` 不是一回事**：

| | 本仓库 `Git trace` | Cursor `Agent Trace` |
|--|-------------------|----------------------|
| 目的 | 追踪 Agent 在哪个仓库、哪个 commit 上工作 | 追踪代码行是人写还是 AI 写 |
| 粒度 | 仓库 / 分支 / commit | 文件 / 行 / 对话 |
| 形态 | 产品功能（API + UI） | 开放归属规范（JSON） |

---

## 与运行时监控的边界

| | `OpenTelemetry`（OTel） | `Agent Trace` |
|--|-------------------------|---------------|
| 管什么 | 运行时：延迟、错误、调用链、token 等 | 代码归属：谁写的、哪次对话 |
| 和 LLM 关系 | 核心无关；另有 GenAI 扩展（仍在 Development） | 直接面向 AI 写代码场景 |
| 是否替代对方 | 否 | 否 |

```
OpenTelemetry  →  系统「怎么跑的」
Agent Trace    →  代码「谁写的」
git blame      →  代码「谁最后提交/改动」
```

---

## 小结

1. **`git blame`**：Git 自己管理，从历史算出每行最后修改者。
2. **`Agent Trace`**：开放 JSON 规范，记录人 / AI / 混合归属；不限定存哪，也不限定只有 Cursor 能读。
3. 二者**互补**，不是互相替代；查归属时常先 blame 再查 Trace。
4. 本仓库的 **Git trace**、以及 **OpenTelemetry**，都是相邻但不同的概念，勿混用。
