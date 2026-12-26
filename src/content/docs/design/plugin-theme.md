---
title: 主题挂载点协议
description: 插件如何向公开主题贡献 UI 片段，以及主题为什么不需要认识插件。
---

公开主题不认识任何插件。它只按自己的布局向固定**挂载点（slot）**取「通用 UI
片段」，由宿主聚合所有声明了该挂载点的已启用插件。

这条边界是刻意的：续费、到期、额度这些业务口径属于插件，主题既不该知道
插件是谁，也不该为某个插件保留字段或位置。新增一类内容只需要新增一个挂载点，
不需要改主题。

## 挂载点（v1）

| 挂载点 | 片段形态 | 摆在哪 |
|---|---|---|
| `node.detail` | `{"type":"facts","items":[{"label","value"}]}` | 节点详情页的事实区 |
| `node.card` | `{"type":"badge","text","tone"}` | 节点卡片右上角的角标 |

`tone` 取 `neutral` / `warn` / `danger`。主题只摆位置，不解释内容。

## manifest 声明

```toml
[theme]
version = 1
slots = ["node.detail", "node.card"]
```

`version` 当前只支持 `1`；`slots` 必须非空且都是已知的挂载点。声明 `[theme]`
后模块必须导出 `render_theme_slot`，否则加载时被拒。

## 插件侧

`render_theme_slot(ptr, len) -> i32` 的返回协议与 `render_page` 相同：经
`host_resp_alloc` 拿缓冲、写入 JSON、返回写入字节数。

入参是宿主给的上下文：

```json
{"slot":"node.detail","nodes":[{"id":7,"name":"edge-1","country":"US","public":true,"created_at":1700000000}]}
```

出参是按节点 id 给的片段：

```json
{"nodes":{"7":[{"type":"facts","items":[{"label":"续费","value":"$12.50 / 月付"}]}]}}
```

## 宿主侧的校验与隔离

- 只接受上面两种片段形态；文本一律纯文本（拒绝 HTML 与控制符），并限制片段条数
  与文本长度。
- 不合法的片段被丢弃并记一条日志，不影响其他插件。
- 单个插件超时、trap 或输出非法时，宿主忽略它的片段——一个插件出问题不会让整个
  主题页面白掉。
- 响应里没有插件身份，也没有任何插件私有数据。

## 主题侧的读法

`GET /api/theme/blocks?slot=<slot>[&node=<id>]`

- `node.detail` 需要 `node`，返回该节点的片段；
- `node.card` 不接受 `node`，一次返回所有可见节点的角标。

可见性与 `/api/nodes` 同一套规则（公开页开关、`public=1`），匿名访客只能看到公开
节点。宿主对同一请求有 30 秒的短缓存。

## 原文链接

- 主题挂载点协议：[`CarlJia/monitor` README](https://github.com/CarlJia/monitor/blob/main/README.md) 「主题挂载点协议」小节