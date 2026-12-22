# 07 · 外围工具 API 速查

> 对应原文件：`tool_api/OCR.ipynb`、`Search-Fetch.ipynb`、`speech_synthesis.ipynb`
> 这三篇基本是官方 API 文档的摘录，**不是核心知识，用到再查这张表即可**，不用背。

---

## 总览：三个工具各干什么

| 工具 | 端点 | 作用 | 鉴权 |
|---|---|---|---|
| OCR | `POST /v1/tools/ocr` | 识别 PDF/Word/PPT/图片里的文字，按页返回 | Bearer Token |
| Search | `POST /v1/tools/search` | 按关键词搜索网页，返回结构化结果 | Bearer Token |
| Fetch | `POST /v1/tools/fetch` | 抓取单个网页，返回 Markdown 正文 | Bearer Token |
| TTS（语音合成） | `POST /v1/tools/tts` 或 WebSocket | 文字转语音 | Bearer Token |
| ASR（语音识别） | `POST /v1/tools/asr` | 音频转文字 | Bearer Token |

> 都是 DeepSeek 自研的原始 JSON API，用与对话 API 相同的 `Authorization: Bearer <API Key>`。

---

## 1. OCR

- 请求：`multipart/form-data`，两个必填字段 `file` + `purpose`
- `purpose` 二选一：`text_recognition`（纯文字文档直接提取，其他逐页识别）/ `rich_layout_recognition`（所有文件逐页识别，带坐标标记）
- 响应：`pages[]` 每页含 `text`、`finish_reason`（`stop` 正常 / `length` 被截断）
- 限制：文件 ≤ 100 MiB、≤ 1000 页；逐页识别结果含 `<｜ref｜>`、`<｜box｜>` 坐标标记（归一化到 0–1000），可用来定位/裁切
- 常见错误码：`400` 表单不合法、`402` 余额不足、`413` 太大、`429` 并发超限

---

## 2. Search & Fetch（联网）

**Search 最小代码**：

```python
import requests
response = requests.post(
    "https://api.deepseek.com/v1/tools/search",
    headers={"Authorization": f"Bearer {os.getenv('DEEPSEEK_API_KEY')}"},
    json={"query": "DeepSeek V4 模型 发布", "count": 5, "need_content": True},
)
response.raise_for_status()
for r in response.json()["results"]:
    print(r["title"], r["url"])
```

- 常用字段：`query`（必填）、`count`（1–50，默认 10）、`need_content`
- 搜索语法：`site:` 限定站点、`-site:` 排除、`-` 排除关键词、`after:` 限定时间
- 结果里 `rerank_score ≥ 1.5` 算优质结果；`snippet` 短摘要、`summary` 长摘要、`content` 全文

**Fetch 最小代码**：

```python
response = requests.post(
    "https://api.deepseek.com/v1/tools/fetch",
    headers={"Authorization": f"Bearer {os.getenv('DEEPSEEK_API_KEY')}"},
    json={"url": "https://api-docs.deepseek.com/zh-cn/guides/search/"},
)
page = response.json()
print(page["title"], page["content"])   # content 是 Markdown 正文
```

- 都是**只读**请求；`408 / 429 / 5xx` 可稍后重试，`402` 先充值，其他 `4xx` 别原样重试。

---

## 3. 语音合成 TTS / 识别 ASR

**TTS**：文字转语音，两种模式
- 整段：`POST /v1/tools/tts`，JSON 传 `text`（≤ 10000 计费字符）、`voice_id`（`stella` 女声默认 / `tide` 男声）、`format`（`wav` 默认 / `pcm`），响应流式返回音频
- 流式：WebSocket `wss://api.deepseek.com/v1/tools/tts`，边生成边发 `{"event": "text", "text": "..."}`，最后发 `{"event": "finish_text"}`；音频是二进制消息
- 语种由文本自动识别，无语种参数；不支持调语速

**ASR**：音频转文字
- `POST /v1/tools/asr`，`multipart/form-data` 的 `file` 字段传音频（16 位 PCM WAV 或 Ogg Opus，≤ 8 MiB，≤ 120 秒）
- 返回 `{"text": "...", "duration_ms": ...}`，**不支持流式识别**

---

## 4. 为什么这三篇不用背

它们本质是「接口字段说明」，属于**查表型资料**：真要用的时候，回到对应 `.ipynb` 或官方文档照着 copy 请求体就行。真正需要吃透的是 `01`–`03` 和 `08`–`09` 里「调用 → 工具 → 智能体循环」这条主线。
