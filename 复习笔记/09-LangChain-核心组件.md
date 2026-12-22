# 09 · LangChain 核心组件（message / model / agent）

> 对应原文件：`core_component/message.ipynb`、`model.ipynb`、`agent.ipynb`
> **全项目最难的三篇**，尤其 `agent.ipynb`（96 个 cell）。这一份帮你把三篇的主线拎出来。
> `model.ipynb` 另有一份更详细的 `model_复习笔记.md`（同目录），可直接配套看。

---

## 先看这三篇各讲什么

| 文件 | 一句话 | 难度 |
|---|---|---|
| `message.ipynb` | 消息的四种类型与三种写法 | ⭐⭐ |
| `model.ipynb` | 初始化 → 调用 → 工具调用 → 结构化输出 | ⭐⭐⭐ |
| `agent.ipynb` | `智能体 = 模型 + Harness`，围绕 ReAct 循环的六大组件与中间件 | ⭐⭐⭐⭐ |

---

## A. message.ipynb：消息体系

**消息 = 模型上下文的基本单位**，包含 Role（角色）、Content（内容）、Metadata（元数据，如 token 用量）。

**四种消息类型**：

| 类型 | 作用 |
|---|---|
| `SystemMessage` | 系统指令，定角色、定规矩 |
| `HumanMessage` | 用户输入（可含文本/图像/音频/文件） |
| `AIMessage` | 模型回复（含文本、`tool_calls`、元数据） |
| `ToolMessage` | 工具执行结果，靠 `tool_call_id` 对应到某次调用 |

**三种等价写法**（这是你之前问过「system prompt 为什么有时写在 messages 里」的答案）：

```python
# ① 文本字符串（单轮、无历史）
model.invoke("Write a haiku about spring")

# ② 消息对象列表（多轮、Agent 推荐，能访问 .content_blocks）
model.invoke([SystemMessage("You are a poetry expert"), HumanMessage("Write a haiku")])

# ③ OpenAI 字典格式（等价）
model.invoke([{"role": "system", "content": "..."}, {"role": "user", "content": "..."}])
```

**⚠️ 这个文件的 cell 54 曾反复报 400**（你踩过的坑），原因和解法：

- 它手动构造了带 `tool_calls` 的 `AIMessage` + `ToolMessage`，再调思考模式的 `model.invoke(messages)`。
- 思考模式下带 `tools` 的历史必须回传 `reasoning_content`，手动构造的消息没有 → 400。
- **解法**：用一个关闭思考模式的模型实例来跑这一格：
  ```python
  model = init_chat_model(
      model="deepseek-flash", model_provider="deepseek",
      api_key=os.getenv("DEEPSEEK_API_KEY"), base_url="https://api.deepseek.com",
      extra_body={"thinking": {"type": "disabled"}},   # 关键
  )
  ```
- 另外，每个代码块都自带 `load_dotenv` + 完整初始化，别依赖前面单元格的副作用（否则单独运行报 `DEEPSEEK_API_KEY must be set`）。

---

## B. model.ipynb：四大板块

（详细版见 `LangChain/core_component/model_复习笔记.md`，这里只列骨架）

1. **初始化**：`init_chat_model(...)`，`model_provider="deepseek"` 必填；`temperature` 管随机性、`max_tokens` 管长度、`timeout`/`max_retries` 管韧性。
2. **调用**：`invoke()` 一次性 / `stream()` 流式 / `batch()` 批量。
3. **工具调用**：`model.bind_tools([...])` → 模型给 `tool_calls` → 你执行 → `ToolMessage` 回灌（对应 `03` 的 LangChain 版）。
4. **结构化输出**：`model.with_structured_output(Movie)` → 直接拿到 Pydantic 对象而非字符串。

**一个关键认知**：`model`、`deepseek_llm`、`model_with_tools`、`model_with_structure` 其实是**同一个模型对象套了不同外壳**（`bind_tools`、`with_structured_output` 返回新对象，不改原模型）。

---

## C. agent.ipynb：🔥 全项目最重（核心中的核心）

### 1. 核心公式与心跳

```
智能体 Agent = 模型 Model + Harness
```

- **模型** = 被关在玻璃瓶里的「超级大脑」
- **Harness** = 给它配的「外骨骼装甲」，围绕循环的一切（提示词、工具、中间件）
- **ReAct 循环（Reasoning and Acting）** = Agent 的心跳：

```
收到任务 → 模型思考：能直接答吗？
   ├─ 能 → 直接输出答案，结束
   └─ 不能 → 调用工具 → 拿到结果 → 塞回上下文 → 再思考（回到开头）
```

**所有 Agent 的难点，本质都是这个循环的各种变体。** 看懂它，后面那些名词就不再是天书。

### 2. Harness 六件套（core components）

用「大脑 + 外骨骼」的比喻记：

| 组件 | 比喻 | 作用 |
|---|---|---|
| `tools` | 手脚 | 模型通过 `Tool Call` 操纵的接口（查天气、计算、搜索） |
| `context` | 情报简报 | 一次性喂给模型的上下文（RAG 文档、聊天记录、网页数据） |
| `subagents` | 外包团队 | 大任务拆给专门的子智能体并行处理 |
| `system prompt` | 员工手册 + KPI | 定义角色、规矩、语气，Harness 的「灵魂」 |
| `memory` | 工作笔记 | 持久化记忆（context 一次性，memory 跨轮/跨天） |
| `skills` | 自动化宏指令 | 比 Tool 更高维：一套组合拳（如「写代码→运行→报错则修复」） |

> **原题自测：Context 与 Memory 有什么区别？** → Context 是一次性的（这次对话用完就没），Memory 是持久化的（靠 `checkpointer` 存，跨会话记得你）。

### 3. 高级 Harness 架构（四大支柱）

原文那张复杂架构图，其实就四大块，每块配若干中间件：

| 支柱 | 包含 | 一句话 |
|---|---|---|
| ① Execution Environment 执行环境 | 代码解释器、沙箱、文件系统 | 给 Agent 手脚和安全工作区（沙箱里 `rm -rf /` 只删虚拟文件） |
| ② Context Management 上下文管理 | Skills、Memory、Summarization、Context offloading、Prompt caching | 上下文窗口有限，精打细算（太长就压缩成摘要，工具返回几万字就存文件只给路径） |
| ③ Delegation 任务委托 | Planning、Subagents | 复杂任务先列计划，再分包给子智能体并行 |
| ④ Steering 实时引导 | Human-in-the-loop | 危险操作前暂停，等人批准再执行 |

另外还有两类生产级中间件：**容错性**（`ModelRetryMiddleware` / `ToolRetryMiddleware`，处理限流超时）、**防护措施**（`PIIMiddleware` 脱敏、内容控制）。

**`create_deep_agent`** = 把上面这套（文件系统、摘要、子智能体、缓存）预装好的高配版，适合长时间编码/研究任务。

### 4. 中间件一览（查表即可）

| 中间件 | 管什么 |
|---|---|
| `FilesystemMiddleware` | 虚拟文件系统 |
| `SummarizationMiddleware` | 历史太长时压缩 |
| `MemoryMiddleware` | 启动时加载持久记忆 |
| `SkillsMiddleware` | 按需加载技能 |
| `SubAgentMiddleware` / `TodoListMiddleware` | 子智能体 / 计划清单 |
| `ModelRetryMiddleware` / `ToolRetryMiddleware` | 失败重试 |
| `PIIMiddleware` | 敏感信息拦截 |
| `HumanInTheLoopMiddleware` | 关键操作前人工审批 |

---

## 重难点 / 坑小结

1. **别被 96 个 cell 吓到**：`agent.ipynb` 是 1 个公式 + 1 个循环 + 6 个组件 + 4 个支柱 + 一堆中间件查表，真正要理解的就是 `ReAct 循环` 和 `agent = model + Harness`。
2. **原文代码里模型写的是 `google_genai:gemini-3.6-flash`**：那是官方文档示例，你复现时换成自己的 `deepseek_llm` 实例即可。
3. **message.ipynb 的 reasoning_content 400**：见 A 节，关思考模式解决。
4. **概念密度最高**：这一篇不用一次啃完，先吃透 ReAct 循环和六件套，中间件的代码等真要用再回来看。

## 自测

1. 默写 `Agent = ? + ?`，并画出 ReAct 循环。
2. Harness 六件套分别是什么？用你自己的比喻复述一遍。
3. Context 和 Memory 的区别？
4. 中间件里，负责「历史太长时压缩」和「危险操作前暂停问人」的分别叫什么？
