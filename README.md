# AI 应用开发学习笔记（DeepSeek API + LangChain）

从「直接调 DeepSeek API」到「用 LangChain 搭生产级智能体」的完整学习仓库。

- **72 个可运行 Jupyter Notebook**：已按官网中文站逐小节重排，保留概念示意图，砍掉抄录式表格堆砌，每篇都是「自己的话讲心智模型 + 自包含代码 + 坑与版本差异 + 自测题」。
- **10 份清爽复习笔记**：[`复习笔记/`](复习笔记/) 下的 Markdown，适合先建立整体地图再回来看 Notebook。
- **统一安全写法**：所有代码从 `.env` 读取 `DEEPSEEK_API_KEY`，仓库内无明文密钥。

---

## 🧭 推荐学习路线

按下面顺序走，不要一上来就翻 `agent.ipynb` 或 `multi_agent_*`：

| 阶段 | 目录 | 数量 | 学什么 | 难度 |
|---|---|---|---|---|
| ① 直调入门 | [`DeepSeek/fast_start`](DeepSeek/fast_start) | 2 | 环境测试、首次调用、思考模式 | ⭐ |
| ② 直调核心 | [`DeepSeek/model_ability`](DeepSeek/model_ability) | 9 | 多轮对话、思考与流式、工具调用、JSON/FIM/前缀续写、缓存、图像理解 | ⭐⭐⭐ |
| ② 外围工具 | [`DeepSeek/tool_api`](DeepSeek/tool_api) | 3 | OCR、搜索抓取、语音合成与识别（用到再查） | ⭐ |
| ③ 框架入门 | [`LangChain/introduction`](LangChain/introduction) | 3 | 安装、LangChain / LangGraph / Deep Agent 关系、CRIS + 记忆实战 | ⭐⭐ |
| ④ 核心组件 | [`LangChain/core_component`](LangChain/core_component) | 8 | `message`、`model`、`tool`、`agent`、短期记忆、流式、事件流、结构化输出 | ⭐⭐⭐⭐ |
| ⑤ 中间件 | [`LangChain/middleware`](LangChain/middleware) | 3 | 概览、内置中间件（护栏 / 重试 / HITL）、自定义中间件 | ⭐⭐⭐ |
| ⑥ 前端 | [`LangChain/frontend`](LangChain/frontend) | 20 | `useStream` 模式、工具调用、HITL、分支/时间旅行、生成式 UI 与 4 个集成库 | ⭐⭐⭐ |
| ⑦ 高级用法 | [`LangChain/advanced`](LangChain/advanced) | 16 | 护栏、运行时、上下文工程、MCP、人工干预、多代理 6 篇、检索、长期记忆 | ⭐⭐⭐⭐ |
| ⑧ Agent 开发 | [`LangChain/agent_dev`](LangChain/agent_dev) | 6 | LangSmith Studio、单元/集成测试、Agent Evals、代理聊天界面 | ⭐⭐⭐ |
| ⑨ 生产 | [`LangChain/production`](LangChain/production) | 2 | 部署（Agent Server / SDK / REST）、LangSmith 可观测性 | ⭐⭐ |

> 官网对照：[LangChain 官方文档中文站](https://docs.langchain.org.cn/oss/python/langchain/overview) · [DeepSeek API 文档](https://api-docs.deepseek.com/zh-cn/)。
> 建议先读 [`复习笔记/00-学习路线与总览.md`](复习笔记/00-学习路线与总览.md) 建立两套 API 的对照表（OpenAI SDK 裸调 vs LangChain 封装），再按上表逐章跑 Notebook。

---

## 📁 全部文件索引

### DeepSeek（14 个，直调 OpenAI 兼容 API）

- `fast_start/`：`test`、`first_calling`
- `model_ability/`：`multi-round_dialogue`、`thinking_model`、`Tool-Calls`、`JSON-Output`、`FIM-completion`、`dialogue_prefix_continuation`、`context_hard_disk_cache`、`image_understanding`、`FilesAPI`
- `tool_api/`：`OCR`、`Search-Fetch`、`speech_synthesis`
- `image/` — 图像理解实践用图片

### LangChain（58 个，按官网中文站章节组织）

- `introduction/`（3）：`install`、`overview`、`accelerated_onboarding`
- `core_component/`（8）：`message`、`model`、`tool`、`agent`、`short_term_memory`、`streaming`、`event_streaming`、`structured_output`
  - 另附 `model_复习笔记.md`（`model.ipynb` 的详细整理版）
- `middleware/`（3）：`overview`、`built_in`、`custom`
- `frontend/`（20）：`overview`、`markdown_messages`、`structured_output`、`reasoning_tokens`、`tool_calling`、`headless_tools`、`human_in_the_loop`、`branching_chat`、`message_queues`、`join_rejoin`、`time_travel`、`generative_ui_overview`、`controlled_generative_ui`、`declarative_generative_ui`、`open_ended_generative_ui`、`integrations_overview`、`ai_elements`、`assistant_ui`、`copilotkit`、`openui`
- `advanced/`（16）：`guardrails`、`runtime`、`context_engineering`、`human_in_the_loop`、`mcp_overview`、`mcp_tools`、`mcp_connections`、`mcp_auth`、`multi_agent_overview`、`multi_agent_subagents`、`multi_agent_handoffs`、`multi_agent_skills`、`multi_agent_router`、`multi_agent_custom_workflow`、`retrieval`、`long_term_memory`
- `agent_dev/`（6）：`studio`、`test_overview`、`unit_testing`、`integration_testing`、`evals`、`chat_ui`
- `production/`（2）：`deploy`、`observability`

### 复习笔记（10 份 Markdown）

[`复习笔记/00-学习路线与总览.md`](复习笔记/00-学习路线与总览.md) 至 `09-LangChain-核心组件.md`，覆盖 DeepSeek 直调与 LangChain 基础；新增章节以 Notebook 本身的讲解格为准。

---

## ⚙️ 运行说明

- 依赖清单见根目录 `requirements.txt`（按 `.venv` 实测版本锁定）；在新建环境里执行 `python -m pip install -r requirements.txt` 安装，再在项目根目录准备 `.env`。
- 虚拟环境在 `.venv/`，在项目根目录执行 `.venv/Scripts/python.exe`（Windows）或先在 PyCharm 里选该解释器。
- 根目录 `.env` 存放 `DEEPSEEK_API_KEY`；所有 Notebook 用 `load_dotenv(find_dotenv(usecwd=True))` 自动向上查找，代码格尽量自包含。
- `.env`、`.venv/`、`_备份_DeepSeek明文key版/`、`*原版备份*.ipynb`、缓存目录均已加入 `.gitignore`，不进入 Git。

**常见报错速查**：

| 报错 | 原因与解法 |
|---|---|
| `DEEPSEEK_API_KEY must be set` | 单独运行单元格时没执行 `load_dotenv`；先跑该 Notebook 的初始化格 |
| `The reasoning_content in the thinking mode must be passed back to the API` | DeepSeek 思考模式下工具调用必须回传 `reasoning_content`；教学示例统一加 `extra_body={"thinking": {"type": "disabled"}}` 关闭思考模式 |
| `init_chat_model` 报错 | 必须显式写 `model_provider="deepseek"`，否则默认按 OpenAI 处理 |
| PyCharm 里改完又变回旧内容 | 外部修改过磁盘文件而 PyCharm 还开着旧标签：关标签 → 提示保存时选「放弃」→ 从项目树重开 |

---

## 🗂️ Git 与备份

已用本地 Git 替代手动备份：历史明文 key 备份保留在 `_备份_DeepSeek明文key版/`（已忽略），正式版本全部可追溯；`LangChain` 各章按提交逐步推进，提交记录见 `git log --oneline`。
