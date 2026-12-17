# BaiNiaoGKD-Info

白鸟GKD 启动器「关于」页的远端信息面板文档（schema 驱动，更新后无需重新发布启动器）。

## about.json（schemaVersion 1）

```json
{
  "schemaVersion": 1,
  "sections": [
    {
      "id": "community",
      "title": { "zh-CN": "社区与支持", "en-US": "Community" },
      "rows": [
        {
          "type": "link",
          "id": "discord",
          "icon": "discord",
          "copyable": true,
          "label": { "zh-CN": "Discord 频道" },
          "description": { "zh-CN": "加入官方社区获取最新动态与帮助" },
          "url": "https://discord.gg/7jSP4qqkM"
        }
      ]
    }
  ]
}
```

### 字段说明

- `sections[].title`、`rows[].label/description/value/text`：纯字符串，或语言映射对象
  `{ "zh-CN": "...", "en-US": "...", "default": "..." }`。启动器按
  `当前语言 → default → zh-CN → 任意非空` 取值。
- 行类型（`rows[].type`）：
  - `link`：`url` 必填（仅 https、不允许带账号密码），`copyable: true` 时行尾显示复制按钮；
    点击行用系统浏览器打开。`icon` 可选：`discord` / `github` / `chat` / `mail` / `qq` / `link`（未知值回退 `link`）。
  - `text`：`label` + `value`，静态信息行。
  - `notice`：`text` 多行文本（`\n` 换行保留），`tone` 可选 `info` / `warning` / `success`。
- 限制：sections ≤ 10、每节 rows ≤ 30；label ≤ 80、description ≤ 200、value ≤ 300、notice ≤ 2000 字符。
- 文案为空（空串或纯空白）的行会被启动器隐藏；某节所有行都被隐藏时，该节标题与卡片整节不显示。
- 不支持 HTML/Markdown 与远端图片（安全考虑）。非法行会被启动器丢弃；整份文档非法时回退到启动器内置面板。
- 拉取通道：`raw.githubusercontent.com` 主源 → `cdn.jsdelivr.net` 镜像（启动器自带缓存与内置回退）。