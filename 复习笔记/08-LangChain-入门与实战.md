# 08 · LangChain 入门与实战

> 对应原文件：`introduction/install.ipynb`、`overview.ipynb`、`accelerated_onboarding.ipynb`

---

## 一句话定位

从「裸调 API」过渡到「用框架搭智能体」：先认清 LangChain 家族的关系，再按 **CRIS 提示词 + 工具 + 记忆** 搭出一个完整能跑的 Agent。

---

## 1. 三个名字的关系（overview 的核心）

| 名字 | 是什么 | 类比 |
|---|---|---|
| **LangChain** | 基础框架：统一的模型接口、消息、工具、Agent | 发动机 + 底盘 |
| **LangGraph** | 编排层：把流程做成「状态图」，支持循环、分支、持久化 | 传动与控制系统 |
| **DeepAgent** (`create_deep_agent`) | 预装好的重型 Agent：默认带文件系统、摘要、子智能体、缓存 | 整车出厂 |

关系一句话：**LangChain 是地基，`create_agent` 是标准智能体，`create_deep_agent` 是给长任务预装了一整套中间件的高配版**。

---

## 2. 把 DeepSeek 接进 LangChain（两种写法，等效）

**写法一：`ChatOpenAI`（兼容 OpenAI 端点）**

```python
from langchain_openai import ChatOpenAI
deepseek_llm = ChatOpenAI(
    model="deepseek-chat",
    api_key=os.getenv("DEEPSEEK_API_KEY"),
    base_url="https://api.deepseek.com/v1",
    temperature=0,
)
```

**写法二：`ChatDeepSeek`（官方封装）**

```python
from langchain_deepseek import ChatDeepSeek
deepseek_llm = ChatDeepSeek(
    model="deepseek-flash",
    api_key=os.getenv("DEEPSEEK_API_KEY"),
    temperature=0,
)
```

> 更推荐第三种 `init_chat_model(model="deepseek-flash", model_provider="deepseek", ...)`——统一入口，换厂商只改一个参数。详见 `09` 和 `model_复习笔记.md`。

---

## 3. 最小 Agent（overview 里那个例子）

```python
from langchain.agents import create_agent

def get_weather(city: str) -> str:
    """Get weather for a given city."""     # docstring 就是给模型看的工具说明
    return f"It's always sunny in {city}!"

agent = create_agent(
    model=deepseek_llm,
    tools=[get_weather],
    system_prompt="You are a helpful assistant",
)
result = agent.invoke({"messages": [{"role": "user", "content": "What's the weather in San Francisco?"}]})
print(result["messages"][-1].content_blocks)
```

对照 `03` 的工具调用，你会发现：**LangChain 的 `create_agent` 把「发起请求 → 解析 tool_calls → 执行函数 → 回传结果 → 再请求」这个循环全包了**，你只管提供模型、工具、提示词。

> `result["messages"][-1]` 是最后一条消息；`.content_blocks` 是 LangChain 1.x 里的内容块列表（比纯 `.content` 信息更丰富）。

---

## 4. 🔥 CRIS 提示词框架（accelerated_onboarding 的精华）

写一个好用的系统提示词，按这四块套：

| 字母 | 含义 | 写什么 |
|---|---|---|
| **C** | Context & Role | 背景与人设：「你是全能严谨的个人助理，名字叫小D」 |
| **R** | Rules & Constraints | 死规矩与边界：「绝不编造工具结果；参数不全必须反问，不能瞎猜」 |
| **I** | Instructions & Workflow | 工作流与步骤：「问天气→先提取城市→调 `get_weather`；闲聊→直接回复」 |
| **S** | Structure & Format | 输出格式规定 |

原文 SYSTEM_PROMPT 用 `# Role / # Capabilities / # Workflow / # Constraints` 分段，就是 CRIS 的落地。

---

## 5. 完整实战 Agent（CRIS + 工具 + 记忆）

这一个文件把 LangChain 的核心组件全串起来了，值得亲手敲一遍：

```python
import os
from dotenv import load_dotenv
from langchain.chat_models import init_chat_model
from langchain.agents import create_agent
from langchain.tools import tool
from langgraph.checkpoint.memory import InMemorySaver

load_dotenv()

# ① 模型：Agent 场景温度调低、加超时和重试
model = init_chat_model(
    model="deepseek-flash", model_provider="deepseek",
    api_key=os.getenv("DEEPSEEK_API_KEY"), base_url="https://api.deepseek.com",
    temperature=0.1, timeout=120, max_retries=5,
)

# ② 系统提示词：CRIS 框架（略，见原文件 cell 47）

# ③ 工具：@tool 装饰器，函数签名 + docstring 就是工具说明书
@tool
def get_weather(city: str) -> str:
    """查询给定城市的天气。参数 city 必须是中文城市名，例如：北京、上海。"""
    return f"{city}今天天气晴朗，气温 22-28 度。"

@tool
def calculate_bmi(height: float, weight: float) -> str:
    """计算 BMI。height 身高(米)，weight 体重(千克)。"""
    return f"您的 BMI 为 {weight / (height ** 2):.2f}。"

# ④ 记忆：InMemorySaver 保存跨轮状态
agent = create_agent(
    model=model, tools=[get_weather, calculate_bmi],
    system_prompt=SYSTEM_PROMPT,
    checkpointer=InMemorySaver(),
)

# ⑤ 多轮对话：thread_id 是区分不同会话的「钥匙」
config = {"configurable": {"thread_id": "user_001"}}
r1 = agent.invoke({"messages": [{"role": "user", "content": "帮我查下杭州天气"}]}, config)
r2 = agent.invoke({"messages": [{"role": "user", "content": "那刚才那个城市适合穿短袖吗？"}]}, config)
print(r2["messages"][-1].content)
```

**记忆机制一句话**：`checkpointer` 负责存，`thread_id` 负责认人。同一个 `thread_id` 能记住上一轮说过什么；换个 `thread_id` 就是全新会话。

**模型参数怎么选**（原文专门讲过）：
- `temperature=0.1`：Agent 要稳定调工具，别太有创意
- `timeout=120`：防止卡死
- `max_tokens=25000`：输出长度上限 = 成本，别无脑调大
- `max_retries=5`：网络不稳时自动重试（原文提醒原代码没写这个，必须补上）

---

## 6. LangSmith（监控者，了解即可）

原文最后一节讲用 LangSmith 做调用链追踪/监控，需要配 `LANGSMITH_*` 环境变量（项目 `.env` 里已预留）。**属于运维/调试工具，初学阶段跳过**，等真要排查 Agent 每一步在干什么时再回来看。

---

## 7. 重难点 / 坑

- **`@tool` 的 docstring 不是注释，是给模型看的工具说明**，写清楚参数和用途，模型才能正确选工具、填参数。
- **字典格式 vs 消息对象**：`{"role": "user", ...}` 和 `HumanMessage(...)` 等价，Agent 场景推荐对象格式（能访问 `.content_blocks`）。
- **别忘 `thread_id`**：不加 `config` 的话每轮都是新会话，`checkpointer` 等于白挂。

## 8. 自测

1. LangChain / LangGraph / DeepAgent 三者是什么关系？
2. CRIS 四个字母分别代表什么？
3. 记忆靠哪两样东西配合？`thread_id` 起什么作用？
