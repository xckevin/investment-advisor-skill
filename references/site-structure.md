# 有知有行专栏爬取

## 已知专栏 ID

| 专栏名 | column_id |
|--------|-----------|
| 投资 ABC | 16 |

## 列表页解析规则

`https://youzhiyouxing.cn/materials?column_id=16` 直接返回包含文章链接的页面。
文章链接格式：`https://youzhiyouxing.cn/materials/{id}?format=md`

正则匹配（用于列表页 markdown 格式）：
```
- \[(.+?)\]\(https?://youzhiyouxing\.cn/materials/(\d+)\?format=md\) \((\d{4}-\d{2}-\d{2})\)
```

## 文章正文获取

每篇文章加 `?format=md` 参数直接返回 Markdown 正文，无需浏览器渲染：
```
GET https://youzhiyouxing.cn/materials/{id}?format=md
```

返回内容通常以 `#` 标题或 `---` front matter 开头。若不含元数据头，脚本自动添加：
```markdown
# {标题}

> 来源：https://youzhiyouxing.cn/materials/{id}
> 日期：{date}
```

## 文件命名规则

```
{date}_{id}_{safe_title}.md
# 示例：2026-04-13_2167_E37_和大卫翁聊聊面对机构投资者.md
```

非法字符（`<>:"/\|?*` 及中文标点）替换/删除，空格转 `_`，最长 80 字符。

## 同步状态文件

每次同步后在输出目录生成 `.sync_state.json`：
```json
{
  "column_id": "16",
  "last_sync": "2026-04-22T11:00:00",
  "total": 54,
  "success": 54,
  "skipped": 50,
  "failed": []
}
```
