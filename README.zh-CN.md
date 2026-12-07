[English](./README.md) · **简体中文** · [Agent 指南](./AGENTS.md)

<img src="./assets/readme/hero.zh-CN.svg" width="100%" alt="GZH888 把 AI 写好的文章原样送进公众号草稿箱：正文只替换图片地址为微信 CDN 地址，其余字节原样送达。">

[产品主页](https://01men.github.io/GZH888/) · [在线试用](https://01men.github.io/GZH888/try.html) · [联系](mailto:961589511@qq.com)

**GZH888** 是一个只做一件事的 MCP 服务：让 AI 助手写好文章，草稿就直接出现在你的微信公众号草稿箱里——排版原样保留，图片存进微信自己的 CDN。不装插件、不写代码、不用自己的服务器。

## 为什么稳

- **输入不合法，就不会执行。** 缺参、超长一律返回明确的报错，不会产生半成品草稿，也不会返回 500。
- **正文原样送达。** GZH888 只改写一处：`img` 标签的 `src` / `data-src`，让图片落到微信 CDN 而不是第三方图床。样式、文本、结构，每个字节都是 AI 产出的原样。
- **单张图片失败，不影响整篇。** 转存失败的图片保留原地址，草稿照常创建。
- **白名单只配一次。** 服务从固定地址访问微信，配置一次，之后每次同步自动完成。
- **凭据只存一处。** AppID 与 AppSecret 只存服务端 SQLite，不同步任何第三方系统；正文与图片不留存。

## 三步接入

### 1. 把 GZH888 的地址加入公众号 IP 白名单（只需一次）

打开[微信开发者平台](https://developers.weixin.qq.com/console)，选择公众号，进入 **公众号 → 开发密钥 → API IP白名单 → 编辑**，加入以下地址：

```text
101.43.28.92
```

<img src="./assets/readme/wechat-ip-whitelist.png" width="100%" alt="微信开发者平台公众号页面：首页 / 公众号 → 基础信息 → 开发密钥 → API IP白名单 → 编辑，白名单中已加入 101.43.28.92。">

这是唯一需要配置的地方。一次配置，永久自动同步。

### 2. 把 MCP 地址填进你的 AI 客户端

任何支持 Streamable HTTP 的 MCP 客户端都能直接连接（Claude、Cursor、Cherry Studio 等），无需任何密钥或卡密。

```json
{
  "mcpServers": {
    "gzh-draft": {
      "url": "https://1253918226-f6rid7vb00.ap-shanghai.tencentscf.com/wxdraft/mcp/"
    }
  }
}
```

### 3. 对 AI 说一句话，发一篇草稿

```text
请把这篇文章发到我的公众号草稿箱。

公众号 AppID：wxYOUR_APPID
公众号 AppSecret：YOUR_SECRET
标题：为什么你的公众号需要一位 AI 排版助手
封面图：https://example.com/cover.jpg
正文：
<section style="font-size:15px;color:#333;line-height:1.8">
  <p>在这里粘贴你的正文，支持完整的内联样式，排版会原样保留。</p>
  <img src="https://example.com/photo.png" style="width:100%">
</section>
```

草稿随后出现在公众号后台「草稿箱」，可以直接预览、发布。每次调用都带上 AppSecret 是最稳的用法；不带时，GZH888 会使用此前调用时保存的凭据。

不想配置客户端？把文章粘贴到[在线试用页](https://01men.github.io/GZH888/try.html)即可。

## 工具

两个工具，Streamable HTTP 传输，JSON-RPC 2.0。

| 工具 | 必填 | 可选 | 作用 |
| --- | --- | --- | --- |
| `bind_account` | `appid`、`appsecret` | — | 校验凭据并存入服务端，之后的调用只需 `appid` |
| `sync_draft_to_wechat` | `appid`、`title`、`cover_url`、`content` | `appsecret`、`author`、`digest` | 上传封面、把正文图片转存到微信 CDN、创建草稿 |

失败时返回 `result.isError = true`，原始说明在 `result.content[0].text`：

```text
❌ 参数错误：缺少必填参数 appid
❌ 未找到该公众号的凭据：wxXXXX。请在调用时带上 appsecret 参数，或先调用 bind_account 绑定。
❌ 绑定失败：获取 access_token 失败: {'errcode': 40013, 'errmsg': 'invalid appid ...'}
```

完整的 `tools/list` 结构和无需凭据的 `curl` 自检见 [Agent 指南](./AGENTS.md)。

## 限制与数据处理

- 每次同步 1 篇；多次调用可发多篇。
- 封面图：png / jpg / jpeg / gif / bmp，单张不超过 10MB。
- 正文图片：微信图文内图片上传接口官方文档写明支持 png、jpg，且在 1MB 以内。转存不了的图片保留原地址，不会阻断整篇。webp 微信不支持。
- 标题最长 64 字，摘要最长 120 字。
- 服务端保存的凭据是尽力而为的缓存：实例回收后可能失效，所以每次调用都带 `appsecret` 才是可靠路径。
- 正文与图片不留存，过程文件用完即删。

---

试用或商务合作：[961589511@qq.com](mailto:961589511@qq.com)
