# GZH888 · 公众号草稿同步 MCP

把文章草稿**原样**同步到微信公众号草稿箱的标准 MCP 服务。

- 产品介绍与接入指南：<https://01men.github.io/GZH888/>
- 在线试用（网页直接发草稿）：<https://01men.github.io/GZH888/try.html>
- MCP 端点：`https://1253918226-f6rid7vb00.ap-shanghai.tencentscf.com/wxdraft/mcp/`
- 健康检查：`https://1253918226-f6rid7vb00.ap-shanghai.tencentscf.com/wxdraft/healthz`

## 三步接入

1. 公众号后台「设置与开发 → 基本配置 → API IP 白名单」加入 `101.43.28.92`
2. 把 MCP 地址配置到你的 AI 客户端（Claude / Cursor / Cherry Studio…）：

```json
{
  "mcpServers": {
    "gzh-draft": {
      "url": "https://1253918226-f6rid7vb00.ap-shanghai.tencentscf.com/wxdraft/mcp/"
    }
  }
}
```

3. 对 AI 说一句话，发一篇草稿（首次附上 AppID + AppSecret 完成绑定，之后只给 AppID 即可）。

## 工具契约

服务只暴露两个工具（协议 Streamable HTTP / JSON-RPC 2.0）：

| 工具 | 参数 | 说明 |
| --- | --- | --- |
| `bind_account` | `appid`、`appsecret` | 绑定公众号凭据。校验通过后存入服务端，之后调用同步工具只需 `appid` |
| `sync_draft_to_wechat` | `appid`、`title`、`cover_url`、`content` | 封面与正文图片转存到该公众号素材库并建立草稿 |

调用顺序：先 `bind_account`（仅首次或更换 Secret 时），再 `sync_draft_to_wechat`。

失败时服务返回 `result.isError = true`，原始说明在 `result.content[0].text`，形如
`❌ 未找到已绑定的公众号APPID：wxXXXX` / `❌ 绑定失败：获取 access_token 失败: {'errcode': 40013, ...}`。

## 目录

| 文件 | 说明 |
| --- | --- |
| index.html | 产品介绍页（GitHub Pages 首页） |
| try.html | 网页一键试用（富文本粘贴 → 直接发草稿） |
| assets/ | 配置指引截图（bind-ip.png） |

## 当前状态与限制

- **免费开放**：不需要卡密或密钥；传入的 `X-Card-Key` 请求头当前不生效。
- **每次同步 1 篇**（微信单篇上限 8，本服务一次一篇），多次调用可发多篇。
- 图片格式 png/jpg/jpeg/gif/bmp，单张 ≤10MB（webp 微信不支持）；标题 ≤64 字。
- 为实现「首次绑定、之后只给 AppID」，服务会保存该公众号的 AppID 与 AppSecret；正文与图片不留存，过程文件用完即删。
- 出口 IP 固定为 `101.43.28.92`，换机器或换云厂商后需同步更新公众号白名单与本仓库文案。

## 维护者备忘

- 本仓库只有静态前端（GitHub Pages，`main` 分支根目录）。**后端不在本仓库**，跑在腾讯云函数上（账号 `1253918226`，服务 `f6rid7vb00`）；2026-11-27 从 CloudBase 迁到 SCF 以获得固定出口 IP。
- 后端源码当前不在任何公开仓库中，改服务端前需先拿到源码与部署权限。
- 前端改动后可用下面的命令自检（无需真实公众号凭据）：

```bash
# 工具列表是否与本文档一致
curl -s -X POST https://1253918226-f6rid7vb00.ap-shanghai.tencentscf.com/wxdraft/mcp/ \
  -H 'Content-Type: application/json' -H 'Accept: application/json, text/event-stream' \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list","params":{}}'

# 未绑定 AppID 时的错误文案（应为「未找到已绑定的公众号APPID」）
curl -s -X POST https://1253918226-f6rid7vb00.ap-shanghai.tencentscf.com/wxdraft/mcp/ \
  -H 'Content-Type: application/json' -H 'Accept: application/json, text/event-stream' \
  -d '{"jsonrpc":"2.0","id":2,"method":"tools/call","params":{"name":"sync_draft_to_wechat",
       "arguments":{"appid":"wxFAKE000000000000","title":"t","cover_url":"https://example.com/c.jpg","content":"<p>x</p>"}}}'
```

- 后端已知问题：参数缺失时直接返回 500 而非参数校验错误（前端已做必填校验规避）。

试用或商务合作：961589511@qq.com
