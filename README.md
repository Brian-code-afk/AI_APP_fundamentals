# AI 应用开发学习笔记（DeepSeek API + LangChain）

本项目的 `.ipynb` 是**官方文档摘录式**的学习笔记（原样保留，方便查阅 API 细节）。
因为原文偏抄录、顺序散、不易复习，另整理了一套清爽版复习笔记：

## 📘 复习笔记入口（推荐从这开始）

先读 [`复习笔记/00-学习路线与总览.md`](复习笔记/00-学习路线与总览.md)，按推荐顺序啃：

| 编号 | 笔记 | 覆盖内容 |
|---|---|---|
| 00 | [学习路线与总览](复习笔记/00-学习路线与总览.md) | 全项目地图、两套 API 对照、避坑清单 |
| 01 | [快速上手与多轮对话](复习笔记/01-快速上手与多轮对话.md) | 第一次调用、无状态 API 与上下文拼接 |
| 02 | [思考模式与流式输出](复习笔记/02-思考模式与流式输出.md) | 思维链、流式/非流式、`reasoning_content` 回传规则 |
| 03 | [工具调用](复习笔记/03-工具调用.md) | Tool Calls 四步循环（第一道分水岭） |
| 04 | [结构化输出与文本补全](复习笔记/04-结构化输出与文本补全.md) | JSON Output、FIM、前缀续写 |
| 05 | [上下文硬盘缓存](复习笔记/05-上下文硬盘缓存.md) | 缓存命中规则（纯概念） |
| 06 | [图像理解与文件 API](复习笔记/06-图像理解与文件API.md) | 三种传图方式、Files API |
| 07 | [外围工具 API 速查](复习笔记/07-外围工具API速查.md) | OCR、Search/Fetch、语音合成与识别 |
| 08 | [LangChain 入门与实战](复习笔记/08-LangChain-入门与实战.md) | 框架关系、CRIS 提示词、完整 Agent |
| 09 | [LangChain 核心组件](复习笔记/09-LangChain-核心组件.md) | message / model / agent、ReAct 循环、Harness 六件套 |

> 另：`LangChain/core_component/model_复习笔记.md` 是 `model.ipynb` 的详细整理版，可与 09 配套看。

---

## 📁 原始目录说明

### DeepSeek（直接调 DeepSeek API）

- `fast_start/`
  - `test.ipynb` — 测试 `.venv` 虚拟环境是否可用
  - `first_calling.ipynb` — 演示首次调用 API（[思考模式文档](https://api-docs.deepseek.com/zh-cn/guides/thinking_mode/)）
- `model_ability/` — 模型能力：思考模式、多轮对话、工具调用、JSON 输出、FIM、前缀续写、上下文缓存、图像理解
- `tool_api/` — 外围工具：OCR、网页搜索与抓取、语音合成与识别
- `image/` — 图像识别实践用的图片

### LangChain（框架封装）

- `introduction/` — 安装、概述（LangChain / LangGraph / DeepAgent 关系）、快速入门实战（CRIS + 记忆）
- `core_component/` — 核心组件：`message`、`model`、`agent`（智能体与 Harness）

---

## ⚙️ 运行说明

- 虚拟环境在 `.venv/`，所有 Notebook 用项目根目录的 `.env` 读取 `DEEPSEEK_API_KEY`（已不使用明文 key）。
- `.env`、`.venv/`、历史备份目录已加入 `.gitignore`，不会进入 Git 仓库。
- 若单独运行某个单元格报 `DEEPSEEK_API_KEY must be set`，请确认该单元格已执行 `load_dotenv`，或先运行过初始化单元格。
