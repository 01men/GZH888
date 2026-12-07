# GZH888 — Agent Guide

Machine-facing companion to the human READMEs ([English](./README.md) · [简体中文](./README.zh-CN.md)). Read this to connect a client, call the tools, or edit this repository. Endpoint facts were last checked against the live service on **2026-12-07**; re-run the checks in [Verify without credentials](#verify-without-credentials) before relying on them.

## Quick facts

| Key | Value |
| --- | --- |
| What it is | Hosted MCP server that creates drafts in a WeChat Official Account (公众号) drafts box |
| Endpoint | `https://1253918226-f6rid7vb00.ap-shanghai.tencentscf.com/wxdraft/mcp/` |
| Transport | Streamable HTTP: `POST` JSON-RPC 2.0 with `Accept: application/json, text/event-stream`; the reply is a JSON body |
| Health | `GET https://1253918226-f6rid7vb00.ap-shanghai.tencentscf.com/wxdraft/healthz` → `{"status":"ok"}` |
| Server identity | `initialize` → `protocolVersion` `2024-11-05`, `serverInfo` `{"name":"公众号文章同步MCP","version":"1.2.0"}` |
| Authentication | None. There is no API key; the caller's WeChat AppID / AppSecret travel as tool arguments |
| Whitelist (set once by the account owner) | `101.43.28.92` at <https://developers.weixin.qq.com/console> → 公众号 → 开发密钥 → API IP白名单 |
| Tools | `bind_account`, `sync_draft_to_wechat` |

No `initialize` handshake or session header is needed for the calls shown here.

## Publish a draft

1. The account owner must have whitelisted `101.43.28.92`. WeChat error `40164` (`invalid ip`) means they have not.
2. Call `sync_draft_to_wechat` with `appid`, `title`, `cover_url`, `content` and — the reliable path — `appsecret`.
3. `bind_account` is optional. It validates credentials and caches them server-side so later calls may omit `appsecret`. Treat that cache as best-effort and keep passing `appsecret`.
4. Read the outcome from `result.isError` and the leading mark of `result.content[0].text`: `✅` success, `❌` failure, `⚠️` validated but not saved.

```bash
curl -sS -X POST 'https://1253918226-f6rid7vb00.ap-shanghai.tencentscf.com/wxdraft/mcp/' \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"sync_draft_to_wechat","arguments":{"appid":"wx…","appsecret":"…","title":"…","cover_url":"https://example.com/cover.jpg","content":"<section style=\"font-size:15px\"><p>…</p><img src=\"https://example.com/a.png\"></section>"}}}'
```

### Client configuration

```json
{
  "mcpServers": {
    "gzh-draft": {
      "url": "https://1253918226-f6rid7vb00.ap-shanghai.tencentscf.com/wxdraft/mcp/"
    }
  }
}
```

This is the generic `mcpServers.<name>.url` shape. Clients that name the transport in a separate field (a `type` key, for example) need that field added; keep the URL exactly as written.

## Tool schemas

Verbatim `result.tools` from the live `tools/list`:

```json
[
  {
    "name": "bind_account",
    "description": "绑定公众号：输入APPID和APPSECRET，验证后存入服务端数据库。",
    "inputSchema": {
      "type": "object",
      "properties": {
        "appid": { "type": "string", "description": "公众号APPID" },
        "appsecret": { "type": "string", "description": "公众号APPSECRET" }
      },
      "required": ["appid", "appsecret"]
    }
  },
  {
    "name": "sync_draft_to_wechat",
    "description": "同步草稿到公众号：传入标题、封面URL、正文HTML，正文图片自动转存微信素材库后推送至草稿箱。appsecret 可选：带上则用本次凭据，不带则用服务已记住的凭据。",
    "inputSchema": {
      "type": "object",
      "properties": {
        "appid": { "type": "string", "description": "公众号APPID" },
        "title": { "type": "string", "description": "文章标题" },
        "cover_url": { "type": "string", "description": "封面图片公网URL" },
        "content": { "type": "string", "description": "正文HTML内容" },
        "appsecret": { "type": "string", "description": "公众号APPSECRET（可选，传入则本次直接使用）" },
        "author": { "type": "string", "description": "作者（可选）" },
        "digest": { "type": "string", "description": "摘要（可选）" }
      },
      "required": ["appid", "title", "cover_url", "content"]
    }
  }
]
```

### Argument rules

| Argument | Used by | Rule |
| --- | --- | --- |
| `appid` | both | Required. Official Account AppID (`wx…`) |
| `appsecret` | `bind_account` (required), `sync_draft_to_wechat` (optional) | Used for this call and cached server-side whenever it is present |
| `title` | `sync_draft_to_wechat` | Required, at most 64 characters |
| `digest` | `sync_draft_to_wechat` | Optional, at most 120 characters |
| `author` | `sync_draft_to_wechat` | Optional, left out of the draft when empty |
| `cover_url` | `sync_draft_to_wechat` | Required. Public `http(s)` URL or `data:` image. Uploaded as permanent material; a failure aborts the call before any draft exists |
| `content` | `sync_draft_to_wechat` | Required. Article HTML |

### How `content` is treated

- Order of work: validate arguments → upload cover → transfer body images → create the draft.
- Inside every image tag, `src` and `data-src` are rewritten together, because WeChat reads `src`.
- Image sources may be `http(s)://…` or `data:image/…;base64,…`.
- Each image is re-uploaded to WeChat's CDN and its address replaced. No other byte of `content` is touched.
- A body image that cannot be transferred keeps its original address and never aborts the draft.
- WeChat-side limits: the cover goes through `material/add_material` (bmp / png / jpeg / jpg / gif, up to 10 MB); body images go through `media/uploadimg`, which WeChat documents as png / jpg under 1 MB. webp is not supported.

### Result strings

All tool results arrive as HTTP 200.

| Situation | `isError` | `content[0].text` |
| --- | --- | --- |
| Draft created | `false` | `✅ 草稿同步成功！草稿media_id：<id>`，plus `，正文图片已转存 <n> 张` when images were transferred |
| Account bound | `false` | `✅ 公众号绑定成功，AppID 已存入服务端数据库。…` |
| Missing argument | `true` | `❌ 参数错误：缺少必填参数 <name>` |
| Title or digest too long | `true` | `❌ 参数错误：标题最长 64 字，当前 <n> 字` / `❌ 参数错误：摘要最长 120 字，当前 <n> 字` |
| No credentials on record | `true` | `❌ 未找到该公众号的凭据：<appid>。请在调用时带上 appsecret 参数，或先调用 bind_account 绑定。` |
| Credentials rejected, or IP not whitelisted | `true` | `❌ 绑定失败：获取 access_token 失败: {'errcode': 40013, …}` (`40013` invalid appid, `40164` invalid ip) |
| Cover upload failed | `true` | `❌ 封面上传失败：…` |
| Draft creation failed | `true` | `❌ 草稿创建失败：…` |
| Validated, but not saved | `true` | `⚠️ 校验通过但凭据写入数据库失败：…。本次调用可继续带上 appsecret 使用。` |

Transport-level problems arrive as JSON-RPC `error` objects; an unknown method returns `{"code":-32601,"message":"Method not found"}`.

## Verify without credentials

```bash
# 1. Liveness → {"status":"ok"}
curl -sS https://1253918226-f6rid7vb00.ap-shanghai.tencentscf.com/wxdraft/healthz

# 2. Contract → exactly two tools: bind_account, sync_draft_to_wechat
curl -sS -X POST https://1253918226-f6rid7vb00.ap-shanghai.tencentscf.com/wxdraft/mcp/ \
  -H 'Content-Type: application/json' -H 'Accept: application/json, text/event-stream' \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list","params":{}}'

# 3. Validation → isError:true with "❌ 参数错误：缺少必填参数 appid"; no request reaches WeChat
curl -sS -X POST https://1253918226-f6rid7vb00.ap-shanghai.tencentscf.com/wxdraft/mcp/ \
  -H 'Content-Type: application/json' -H 'Accept: application/json, text/event-stream' \
  -d '{"jsonrpc":"2.0","id":2,"method":"tools/call","params":{"name":"sync_draft_to_wechat","arguments":{}}}'
```

Do not "test" with made-up `appid` / `appsecret` values: those calls still reach WeChat's token API from the service's whitelisted address and use up its daily quota.

## Editing this repository

### Orientation

This repository is the public front-end of GZH888 and nothing else: a GitHub Pages site served from the root of `main`, plus the READMEs. The MCP server is out of tree (Tencent Cloud SCF, `ap-shanghai`, fixed egress) and its code, configuration and deployment notes never belong here. There is no build step, no CI, no package manifest and no license file.

| Path | Role | Keep in sync with |
| --- | --- | --- |
| `README.md` | English README, GitHub landing page | `README.zh-CN.md`, `AGENTS.md` |
| `README.zh-CN.md` | Chinese README | `README.md`, `AGENTS.md` |
| `AGENTS.md` | This guide | both READMEs |
| `index.html` | Product page (Pages index) | endpoint, whitelist address, tool names, credential wording |
| `try.html` | Web playground; calls the endpoint from the browser | same as `index.html` |
| `assets/readme/hero.svg`, `assets/readme/hero.zh-CN.svg` | README heroes: one layout, two languages | each other |
| `assets/readme/wechat-ip-whitelist.png` | Whitelist walkthrough screenshot | current console UI |
| `assets/bind-ip.png` | Earlier console screenshot, still used by `index.html` | — |
| `.nojekyll` | Lets Pages serve `assets/` as-is | — |

### Rules

- **Facts must match the live service.** Endpoint, the whitelist address, whitelist console path, tool and argument names, limits and error strings appear in several files. Change them everywhere in the same commit and confirm with the checks above.
- **The three views carry the same substance.** A change to one README is a change to both and, when it concerns the contract, to this guide.
- **Human READMEs carry no operations detail.** Deployment, function names, storage paths, backup jobs and local paths stay out of this public repository.
- **Every fact lives in text.** Images illustrate; they never carry the only copy of an address, command or limit.
- **No badges, section banners or decorative imagery.** The two heroes are the only generated visuals, and they reuse the palette of `index.html`.

### Before you finish

1. Every local image referenced by the READMEs exists, and each SVG keeps `<title>`, `<desc>` and a `viewBox` and contains no `<script>` or `<foreignObject>`.
2. Nothing staged contains a secret, a real AppID / AppSecret, a personal path, a raw log or an unredacted screenshot.
3. Endpoint, the whitelist address and tool facts read identically in `README.md`, `README.zh-CN.md` and this file — and in `index.html` / `try.html` if you touched them.
4. Open `index.html` and `try.html` from the repository root to confirm the relative asset paths still resolve.
