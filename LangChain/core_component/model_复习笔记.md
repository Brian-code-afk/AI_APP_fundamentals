# LangChain 模型（Model）复习笔记

> 整理自 `model.ipynb`。原文是官方文档摘录，顺序散、有笔误，本笔记按「能看懂 + 能跑通」重排。
> 原文件保留不动，本笔记是复习用的干净版。

---

## 0. 先记住一句话

**模型（Model）就是 Agent 的「大脑」。** 这个文件教你三件事：

1. 怎么把 DeepSeek 接进 LangChain（初始化）
2. 怎么让大脑干活（调用：`invoke` / `stream` / `batch`）
3. 怎么让大脑按规矩干活（工具调用、结构化输出）

整个文件 99 个 cell，其实只讲这四块：

| 板块 | 原文 cell | 一句话 |
| --- | --- | --- |
| ① 初始化模型 | 12–40 | `init_chat_model(...)` 造一个模型对象 |
| ② 调用模型 | 41–61 | `invoke` 一次性 / `stream` 流式 / `batch` 批量 |
| ③ 工具调用 | 62–87 | `bind_tools` 绑定工具 → 模型请求 → 你执行 → 结果回灌 |
| ④ 结构化输出 | 88–98 | `with_structured_output(Pydantic类)` 直接拿对象 |

---

## 1. 初始化模型

### 核心代码（可运行）

```python
import os
from dotenv import load_dotenv
from langchain.chat_models import init_chat_model

load_dotenv()   # 读取 .env 里的 DEEPSEEK_API_KEY

model = init_chat_model(
    model="deepseek-flash",
    model_provider="deepseek",          # 必须写！否则默认按 OpenAI 处理
    api_key=os.getenv("DEEPSEEK_API_KEY"),
    base_url="https://api.deepseek.com",
)
```

### 要点

- `init_chat_model` 是**统一入口**：不管用 OpenAI、Anthropic 还是 DeepSeek，都是这个函数，只改 `model_provider` 和相关参数。这就是 LangChain 的价值——**换模型不用改业务逻辑**。
- `model_provider="deepseek"` 很关键。原文 cell 14 写了，但 cell 35/39/68 又漏了，**统一都写上**。
- `load_dotenv()` 从 `.env` 文件读密钥，避免把 key 硬编码在代码里（原文 `first_calling.ipynb` 里硬编码了一个 key，不安全）。

### 参数表（已修正原文错误）

| 参数 | 作用 | 建议 |
| --- | --- | --- |
| `model` | 模型名，必填；也可写 `"deepseek:deepseek-flash"` 同时指定厂商 | — |
| `model_provider` | 厂商标识 | DeepSeek 必填 |
| `api_key` | 密钥 | 用环境变量，别硬编码 |
| `base_url` | API 地址 | DeepSeek 填 `https://api.deepseek.com` |
| `temperature` | 随机性，越高越有创意，越低越确定 | Agent 场景建议 0～0.1 |
| `max_tokens` | **输出长度上限**（不是随机性！原文 cell 29 写错了） | 2000～8000 够用；越大越贵 |
| `timeout` | 请求超时秒数（原文 cell 30 写成 `time_out`，错了） | 长任务设 120～300 |
| `max_retries` | 失败重试次数，指数退避 | 网络不稳设 10～15；429/5xx 会重试，401/404 不重试 |

> 一句话记：`temperature` 管「怎么答」，`max_tokens` 管「答多长」，`timeout`/`max_retries` 管「别卡死」。

---

## 2. 调用模型

### 三种调用方法

| 方法 | 返回 | 场景 |
| --- | --- | --- |
| `invoke()` | 一个完整的 `AIMessage` | 最常用，等全部生成完 |
| `stream()` | 迭代器，逐块 `AIMessageChunk` | 打字机效果 |
| `batch()` / `batch_as_completed()` | 整批结果 / 谁先完成先给 | 批量任务，后者可能乱序 |

### 2.1 单次调用

```python
response = model.invoke("Why do parrots have colorful feathers? Tell me in Chinese!")
print(response)      # AIMessage(...)
print(response.text) # 只看文本
```

### 2.2 多轮对话：消息有两种写法，效果一样

```python
# 写法 A：字典格式（简单脚本、调试时用）
conversation = [
    {"role": "system", "content": "You are a translator."},
    {"role": "user", "content": "Translate: I love programming."},
    {"role": "assistant", "content": "我热爱编程。"},
    {"role": "user", "content": "Translate: I love building apps."},
]
response = model.invoke(conversation)

# 写法 B：消息对象格式（Agent / 工具调用 / 多模态时用）
from langchain.messages import SystemMessage, HumanMessage, AIMessage
conversation = [
    SystemMessage("You are a translator."),
    HumanMessage("Translate: I love programming."),
    AIMessage("我热爱编程。"),
    HumanMessage("Translate: I love building apps."),
]
response = model.invoke(conversation)
```

> 这就是你之前问的「system prompt 为什么有时写在 message 里」的答案：**两种都行，LangChain 内部自动转换**。Agent 场景推荐对象格式，因为能访问 `.content_blocks` 等属性。

### 2.3 流式输出

```python
for chunk in model.stream("Why do parrots have colorful feathers?"):
    if chunk.text:
        print(chunk.text, end="", flush=True)
```

- `invoke()` 返回**一个** `AIMessage`；`stream()` 返回**多个** `AIMessageChunk`。
- 每个 chunk 只是一小部分文本，块之间用 `+` 相加可拼成完整消息。
- 这和你在 DeepSeek 部分学的 `delta` 是同一个道理，只是 LangChain 换了个名字叫 `AIMessageChunk`。

### 2.4 批量处理

```python
for response in model.batch_as_completed([
    "Why do parrots have colorful feathers?",
    "How do airplanes fly?",
    "What is quantum computing?",
]):
    print(response)
```

`batch_as_completed()` 结果可能乱序，每个结果带输入索引用于匹配。要限制并发数：

```python
model.batch(list_of_inputs, config={"max_concurrency": 5})
```

---

## 3. 工具调用（最难，但最重要）

### 核心认知

**模型自己不会执行函数**，它只会输出「我要调哪个工具、参数是什么」。真正的执行由你（或 Agent 循环）完成。

工具 = 两部分配对：

- **Schema**：工具名、描述、参数定义（模型靠这个判断何时调用）
- **函数**：真正干活的 Python 函数

### 3.1 最小完整示例（配合之前那张 messages 变身图看）

```python
from langchain.tools import tool

# 1. 定义工具：@tool 装饰器把普通函数变成模型能看懂的工具
@tool
def get_weather(location: str) -> str:
    """Get the weather at a location."""   # 这行 docstring 千万别删！模型靠它判断
    return f"It's sunny in {location}."

# 2. 绑定工具，得到一个"带工具的大脑"
model_with_tools = model.bind_tools([get_weather])

# 3. 三步循环
messages = [{"role": "user", "content": "What's the weather in Boston?"}]

# 第 1 次 invoke：模型决定调工具
ai_msg = model_with_tools.invoke(messages)
messages.append(ai_msg)                    # 把模型的工具请求塞回 messages

# 执行工具，把结果作为 ToolMessage 塞回
for tool_call in ai_msg.tool_calls:
    tool_result = get_weather.invoke(tool_call)
    messages.append(tool_result)

# 第 2 次 invoke：模型结合结果生成最终回答
final_response = model_with_tools.invoke(messages)
print(final_response.text)
```

### 3.2 记忆方法：messages 的「四次变身」

```
① 提问前      [user]
② 第1次invoke [user, ai_msg(含 tool_calls)]
③ 执行工具后  [user, ai_msg, ToolMessage(结果)]
④ 第2次invoke [user, ai_msg, ToolMessage, AIMessage(最终回答)]
```

**每一步都是往同一个列表里追加消息**——理解这一点，这段代码就通了。

### 3.3 其他三种工具调用模式（了解即可）

```python
# 强制调用工具
model_with_tools = model.bind_tools([get_weather], tool_choice="any")

# 并行调用：模型可能一次返回多个 tool_calls，逐个执行
for tool_call in response.tool_calls:
    ...

# 流式工具调用：参数是一点一点来的
for chunk in model_with_tools.stream("..."):
    for tc in chunk.tool_call_chunks:
        ...   # 用 gathered = gathered + chunk 累加可拼完整
```

> 关键点：工具返回的 `ToolMessage` 带 `tool_call_id`，用来和原始调用配对。这和你 DeepSeek 笔记里 `role: "tool"` + `tool_call_id` 是同一个机制。

---

## 4. 结构化输出

### 核心认知

**让模型按你定义的格式输出，直接拿到 Python 对象**，不用去解析字符串。

### 可运行示例

```python
from pydantic import BaseModel, Field

# 1. 用 Pydantic 类定义"我要什么"
class Movie(BaseModel):
    """A movie with details."""
    title: str = Field(description="The title of the movie")
    year: int = Field(description="The year the movie was released")
    director: str = Field(description="The director of the movie")
    rating: float = Field(description="The movie's rating out of 10")

# 2. 包装模型
model_with_structure = model.with_structured_output(Movie)

# 3. 调用，直接得到 Movie 对象
response = model_with_structure.invoke("Provide details about the movie Inception")
print(response.title, response.year)   # Inception 2010
```

### 要点

- `Field(description=...)` 里的描述会发给模型，**写得越清楚，模型填得越准**。
- 想要 token 用量等原始信息，加 `include_raw=True`，返回 `{"raw": AIMessage, "parsed": Movie, "parsing_error": None}`。
- Schema 可以嵌套（类里套类，用 `list[Actor]` 等），原文 cell 98 有例子。
- 三种底层方法 `json_schema` / `function_calling` / `json_mode` 暂时不用深究，知道有得选就行。

---

## 5. 别被变量名绕晕

原文里 `model`、`deepseek_llm`、`model_with_tools`、`model_with_structure` 换来换去，其实：

| 名字 | 本质 |
| --- | --- |
| `deepseek_llm` / `model` | 同一个模型对象，只是变量名不同 |
| `model_with_tools` | `model.bind_tools(...)` 返回的新对象 |
| `model_with_structure` | `model.with_structured_output(...)` 返回的新对象 |

**`bind_tools` 和 `with_structured_output` 都不会改动原模型，而是返回一个"加了新能力"的新对象。** 记住这句，那些名字就不再绕了。

---

## 6. 原文笔误清单（复习时别被带偏）

| cell | 原文问题 | 正确 |
| --- | --- | --- |
| 29 | `max_tokens` 说明写成「控制随机性」 | 应是「输出长度上限」 |
| 30 | 参数名写成 `time_out` | 应是 `timeout` |
| 74 | 「以下 me是 how 到做到这一点的简单示例」 | 残句，忽略 |
| 14 vs 35/39/68 | `model_provider` 有的写有的没写 | 统一都写 `model_provider="deepseek"` |
| 15 / 45 | `deepseek_llm` 与 `model` 混用 | 统一用一个变量名 |

---

## 7. 自测（能答上来就真懂了）

1. `invoke()` 和 `stream()` 返回的对象有什么不同？
2. 工具调用为什么要 invoke 两次？中间那步做了什么？
3. `temperature` 和 `max_tokens` 分别管什么？
4. `ToolMessage` 里的 `tool_call_id` 有什么用？
5. `with_structured_output(Movie)` 之后，invoke 返回的是什么类型？

<details>
<summary>参考答案</summary>

1. `invoke` 返回一个完整 `AIMessage`；`stream` 返回多个 `AIMessageChunk` 迭代器，可 `+` 拼接。
2. 第一次 invoke 让模型产出 tool_calls；中间执行工具并把结果作为 ToolMessage 塞回 messages；第二次 invoke 让模型结合结果生成最终回答。
3. `temperature` 管随机性/创造性；`max_tokens` 管输出长度上限，直接影响成本。
4. 把工具结果和原始调用请求配对，模型靠它知道结果对应哪次调用。
5. 返回 `Movie` 对象（Pydantic 模型实例），可直接 `.title`、`.year` 访问字段。

</details>

---

## 8. 建议的复习顺序

1. 先读第 0 节，建立「四块」框架
2. 抄一遍第 1 节初始化代码，跑通 `invoke`
3. 抄一遍第 2 节三种调用，重点感受 `stream`
4. 抄一遍第 3 节工具调用三步循环，对着 messages 变身图理解
5. 最后看第 4 节结构化输出
6. 用第 7 节自测检验

> 一句话总结：**这个文件就是「造大脑 → 用大脑 → 给大脑装工具 → 让大脑按格式说话」。**
