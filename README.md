**English** · [简体中文](./README.zh-CN.md) · [Agent guide](./AGENTS.md)

<img src="./assets/readme/hero.svg" width="100%" alt="GZH888 delivers AI-written articles verbatim to a WeChat drafts box. Inside the article HTML only the image URL is rewritten to WeChat's CDN; everything else is sent byte-for-byte.">

[Website](https://01men.github.io/GZH888/) · [Web playground](https://01men.github.io/GZH888/try.html) · [Contact](mailto:961589511@qq.com)

**GZH888** is an MCP server with one job: ask your AI assistant for an article, and the draft lands in your WeChat Official Account (公众号) drafts box — formatting intact, images stored on WeChat's own CDN. No plugin, no code, no server of your own.

## Why it holds up

- **Invalid input never reaches WeChat.** A missing or oversized parameter comes back as a clear error message — never a half-published draft, never a `500`.
- **Your HTML is sent as-is.** GZH888 rewrites exactly one thing: the `src` / `data-src` of `img` tags, so images live on WeChat's CDN instead of a third-party host. Styles, text and structure arrive byte-for-byte as your AI wrote them.
- **One broken image can't sink an article.** An image that fails to transfer keeps its original address, and the draft is still created.
- **Set the whitelist once.** The service calls WeChat from a fixed address. Add it one time, and every sync after that is automatic.
- **Credentials stay in one place.** AppID and AppSecret are kept only in the server's SQLite and are never synced to any third-party system. Article bodies and images are not retained.

## Get started

### 1. Whitelist GZH888's address — once

Open the [WeChat Developer Platform](https://developers.weixin.qq.com/console), pick your Official Account, then go to **公众号 → 开发密钥 → API IP白名单 → 编辑** and add this address:

```text
101.43.28.92
```

<img src="./assets/readme/wechat-ip-whitelist.png" width="100%" alt="WeChat Developer Platform, Official Account page: 首页 / 公众号 → 基础信息 → 开发密钥 → API IP白名单 → 编辑, with 101.43.28.92 in the whitelist field.">

That is the only configuration there is. Set it once, and every sync from then on is automatic.

### 2. Add the MCP URL to your AI client

Any MCP client that speaks Streamable HTTP can connect — Claude, Cursor, Cherry Studio and the like. No access key or license code is required.

```json
{
  "mcpServers": {
    "gzh-draft": {
      "url": "https://1253918226-f6rid7vb00.ap-shanghai.tencentscf.com/wxdraft/mcp/"
    }
  }
}
```

### 3. Ask for a draft

```text
Post this article to my WeChat Official Account drafts box.

AppID: wxYOUR_APPID
AppSecret: YOUR_SECRET
Title: Why your newsletter deserves an AI typesetter
Cover: https://example.com/cover.jpg
Body:
<section style="font-size:15px;color:#333;line-height:1.8">
  <p>Paste your article here — inline styles are kept as-is.</p>
  <img src="https://example.com/photo.png" style="width:100%">
</section>
```

The draft then shows up in your Official Account's drafts box (公众号后台 → 草稿箱), ready to review and publish. Passing `AppSecret` with every call is the most reliable setup; when you leave it out, GZH888 falls back to the credentials saved by an earlier call.

Prefer not to configure a client? Paste the article into the [web playground](https://01men.github.io/GZH888/try.html).

## Tools

Two tools, Streamable HTTP transport, JSON-RPC 2.0.

| Tool | Required | Optional | What it does |
| --- | --- | --- | --- |
| `bind_account` | `appid`, `appsecret` | — | Verifies the credentials and stores them server-side, so later calls need `appid` only |
| `sync_draft_to_wechat` | `appid`, `title`, `cover_url`, `content` | `appsecret`, `author`, `digest` | Uploads the cover, re-hosts body images on WeChat's CDN, creates the draft |

Failures come back as `result.isError = true` with the reason in `result.content[0].text`:

```text
❌ 参数错误：缺少必填参数 appid
❌ 未找到该公众号的凭据：wxXXXX。请在调用时带上 appsecret 参数，或先调用 bind_account 绑定。
❌ 绑定失败：获取 access_token 失败: {'errcode': 40013, 'errmsg': 'invalid appid ...'}
```

The complete `tools/list` schema and credential-free `curl` checks are in the [Agent guide](./AGENTS.md).

## Limits and data handling

- One draft per call; call again for more.
- Cover image: png, jpg, jpeg, gif or bmp, up to 10 MB.
- Images inside the article: WeChat's in-article image upload documents a 1 MB limit for png and jpg. Anything that cannot be transferred keeps its original address and never blocks the draft. webp is not supported by WeChat.
- Title up to 64 characters, digest up to 120.
- Saved credentials are a best-effort cache: they can disappear when the server instance is recycled, which is why passing `appsecret` on every call is the reliable path.
- Article bodies and images are not retained; temporary files are deleted as soon as they have been used.

---

Trial support and commercial licensing: [961589511@qq.com](mailto:961589511@qq.com)
