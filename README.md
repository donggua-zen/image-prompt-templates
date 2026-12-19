# Image Prompt Templates

一组用于 AI 图像生成的**提示词模板**（149 条），带示例图、参考图槽位与文本变量占位。
数据全部放在这个仓库里：客户端只需拉 `index.json`，图片是仓库里的 `images/` 下的 webp。

## 文件

```
index.json        模板清单
images/<id>.webp  每条模板的示例图（长边 ≤ 1280px）
NOTICE.md         来源与授权
```

## index.json

```json
{
  "schema": "image-prompt-templates",
  "schemaVersion": 1,
  "count": 149,
  "imageFormat": "webp",
  "templates": [
    {
      "id": "…",
      "title_zh": "…",
      "title_en": "…",
      "prompt": "…含 {@refpic1} 和 {@product} 的提示词…",
      "image": "images/<id>.webp",
      "recommended_model": "GPT Image 2",
      "ref_count": 1,
      "variables": [{"name": "product", "default": "Four Loko"}],
      "license": "CC0-1.0",
      "attribution_required": false,
      "source_url": "https://github.com/…"
    }
  ]
}
```

字段：

| 字段 | 说明 |
|---|---|
| `id` | 模板稳定 id |
| `title_zh` / `title_en` | 中英标题 |
| `prompt` | 提示词正文（含下面的占位 DSL） |
| `image` | 相对本仓库根目录的示例图路径 |
| `recommended_model` | 该提示词适配的模型（如 GPT Image 2 / GPT-4o / Nano Banana Pro） |
| `ref_count` | 需要几张参考图（等于 `{@refpicN}` 的最大编号） |
| `variables` | 文本变量默认值 `[{name, default}]` |
| `license` / `attribution_required` / `source_url` | 授权信息与来源 |

## 占位 DSL

所有占位只用一种写法 `{@name}`（`name` 仅小写字母、数字、下划线）：

- `{@refpic1}` `{@refpic2}` … —— **参考图**：按首次出现顺序从 1 连续编号；客户端渲染为第 N 张参考图上传槽
- `{@product}` `{@scene}` … —— **文本变量**：值取 `variables` 里的 `default`（客户端可让用户改）

一条正则即可解析：`/\{@([a-z0-9_]+)\}/g`（`^refpic\d+$` 是参考图，其余是文本变量）。

## 访问方式

- jsDelivr（推荐，国内可达）：`https://cdn.jsdelivr.net/gh/<owner>/<repo>@<tag>/index.json`
- GitHub raw：`https://raw.githubusercontent.com/<owner>/<repo>/<tag>/index.json`

图片用同一 base 拼 `<base>/${template.image}`。

## 授权

见 [NOTICE.md](NOTICE.md)。模板示例图来自公开仓库，按其原始协议（多为 CC0-1.0）收录。
