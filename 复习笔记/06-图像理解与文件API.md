# 06 · 图像理解与文件 API

> 对应原文件：`model_ability/image_understanding.ipynb`、`FilesAPI.ipynb`
> 两篇关联紧密（图像可以用 Files API 上传后引用），放一起记。属于「用到再查」，记清三种传图方式即可。

---

## 一句话定位

`deepseek-flash` 支持看图。给模型传图有**三种方式**，本质都是把 `content` 从纯字符串换成「内容块数组」。

---

## 1. 三种传图方式

| 方式 | 内容块写法 | 适用场景 | 限制 |
|---|---|---|---|
| ① Base64 内联 | `{"type": "image_url", "image_url": {"url": "data:image/png;base64,..."}}` | 本地文件最简单 | 计入 48 MiB 请求体；单图 ≤ 32 MiB |
| ② 外部 URL | `{"type": "image_url", "image_url": {"url": "https://..."}}` | 图已在公网 | URL ≤ 8192 字符，单图 ≤ 32 MiB，60 秒内下载完 |
| ③ Files API `file_id` | `{"type": "file", "file_id": "file-api-..."}` | 多请求复用、图较大 | 单图可达 64 MiB，不受 32 MiB 限制 |

**方式 ① 最小代码**：

```python
import base64
with open("../image/image.png", "rb") as f:
    b64 = base64.b64encode(f.read()).decode("utf-8")

response = client.chat.completions.create(
    model="deepseek-flash",
    messages=[{"role": "user", "content": [
        {"type": "text", "text": "这张图片里有什么？"},
        {"type": "image_url", "image_url": {"url": f"data:image/png;base64,{b64}"}},
    ]}],
)
print(response.choices[0].message.content)
```

> 关键结构：`content` 是**数组**，同时放文字块和图片块。

---

## 2. Files API 四步（上传 → 引用）

```python
# 上传
with open("../image/image.png", "rb") as f:
    uploaded = client.files.create(file=f, purpose="user_data")
print(uploaded.id)   # file-api-xxxxxxxx

# 在对话里用 file_id 引用
response = client.chat.completions.create(
    model="deepseek-flash",
    messages=[{"role": "user", "content": [
        {"type": "text", "text": "这张图片里有什么？"},
        {"type": "file", "file_id": uploaded.id},
    ]}],
)
```

其他操作：`client.files.list()` 列出、`client.files.retrieve(id)` 查询、`client.files.delete(id)` 删除。

**`purpose` 要分清**：
- 图片 / 纯文本 / 表格 / 电子书 → `user_data`
- 上传 PDF、Word、PPT 等**文档** → `text_recognition` 或 `rich_layout_recognition`（文档在上传时自动解析）

> ⚠️ 两个坑：① 上传文档时 `purpose` 字段必须写在 `file` 字段**之前**；② 用 `user_data` 上传 PDF/Word/PPT 会返回 400。

---

## 3. 细节级别与计费（了解即可）

- `image_url` 可选 `detail` 字段：`low`（缩到 512×512，更快更省）、`original` / `high` / `auto`（保留原图）。
- 图片按尺寸换算 token，与文本一起计费，**单张上限 1024 token**（超大图会被自动缩放，所以 2000×2000 和 5000×5000 计费一样）。
- 图片可出现在 `user` / `system` / `tool` 消息里；**放进 `assistant` 消息会报 400**。
- `file_id` 与 `file_data`（base64 内联）互斥，不能同时给。

---

## 4. 自测

1. 传本地图片有哪三种方式？各自适合什么情况？
2. 上传 PDF 文档时 `purpose` 该填什么？为什么不能用 `user_data`？
3. 为什么超大图不会比中等图更贵？
