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

3. 对 AI 说一句话，发一篇草稿（首次附上 AppID + AppSecret 完成绑定）。

## 工具契约

服务只暴露两个工具（协议 Streamable HTTP / JSON-RPC 2.0）：

| 工具 | 必填参数 | 可选参数 | 说明 |
| --- | --- | --- | --- |
| `bind_account` | `appid`、`appsecret` | — | 校验并绑定公众号凭据，存入服务端缓存并同步一条记录到飞书多维表格 |
| `sync_draft_to_wechat` | `appid`、`title`、`cover_url`、`content` | `appsecret`、`author`、`digest` | 封面与正文图片转存到微信素材库 / CDN 后建立草稿 |

**凭据怎么给**：`sync_draft_to_wechat` 带上 `appsecret` 最可靠；不带则用服务端缓存的凭据。
服务端缓存是尽力而为（SCF 实例回收后会失效），所以「每次都带上 AppSecret」是最稳的用法；
`bind_account` 的作用是校验 + 写入飞书表格。

**图片怎么处理**：正文里的 `<img>` 会解析出 `src` / `data-src`，图片下载后经
`media/uploadimg` 上传，再把地址替换成微信 CDN 地址——**除图片地址外正文其余字节不动**，
样式、文本、结构零改动。`src` 与 `data-src` 一起替换（微信读 `src`）。单张图片失败不阻断整篇。

失败时服务返回 `result.isError = true`，原始说明在 `result.content[0].text`：

```
❌ 参数错误：缺少必填参数 appid
❌ 未找到该公众号的凭据：wxXXXX。请在调用时带上 appsecret 参数，或先调用 bind_account 绑定。
❌ 绑定失败：获取 access_token 失败: {'errcode': 40013, 'errmsg': 'invalid appid ...'}
```

## 目录

| 文件 | 说明 |
| --- | --- |
| index.html | 产品介绍页（GitHub Pages 首页） |
| try.html | 网页一键试用（富文本粘贴 → 直接发草稿） |
| assets/ | 配置指引截图（bind-ip.png） |

## 当前状态与限制

- **无需任何密钥或卡密**，直接填 MCP 地址即可调用。
- **每次同步 1 篇**（多次调用可发多篇）。图片 png/jpg/jpeg/gif/bmp，单张 ≤10MB（webp 微信不支持）；标题 ≤64 字，摘要 ≤120 字。
- 服务端会缓存公众号凭据（SQLite，随 SCF 实例回收失效）；正文与图片不留存，过程文件用完即删。
- 出口 IP 固定为 `101.43.28.92`，换机器或换云厂商后需同步更新公众号白名单与本仓库文案。

## 维护者备忘

- 本仓库只有静态前端（GitHub Pages，`main` 分支根目录）。**后端不在本仓库**，跑在腾讯云函数上：
  SCF Web 函数 `MCP-wechat-GZH`（namespace `default`，地域 `ap-shanghai`，Python3.10，512MB，固定 EIP `101.43.28.92`）。
- 后端源码本地仓库：`~/projects/MCP-wechat-GZH`（含 README / DEPLOY.md / .env.example）。
  部署方式：`zip` 打包 → `tccli scf UpdateFunctionCode --FunctionName MCP-wechat-GZH --Namespace default --ZipFile fileb://code.zip --InstallDependency TRUE --Publish`。
- ⚠️ 依赖**不要**打进包里，用 `--InstallDependency TRUE` 让平台按 `requirements.txt` 安装（原线上包 76MB 就是把依赖打进去的）。
- 密钥一律走函数环境变量，`.env` 不进代码包（线上旧包里的 `.env` 含飞书密钥，建议轮换）。
- 前端改动后可用下面的命令自检（无需真实公众号凭据）：

```bash
# 工具列表是否与本文档一致
curl -s -X POST https://1253918226-f6rid7vb00.ap-shanghai.tencentscf.com/wxdraft/mcp/ \
  -H 'Content-Type: application/json' -H 'Accept: application/json, text/event-stream' \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list","params":{}}'

# 故意缺参数：应返回「❌ 参数错误：缺少必填参数 appid」，而不是 500
curl -s -X POST https://1253918226-f6rid7vb00.ap-shanghai.tencentscf.com/wxdraft/mcp/ \
  -H 'Content-Type: application/json' -H 'Accept: application/json, text/event-stream' \
  -d '{"jsonrpc":"2.0","id":2,"method":"tools/call","params":{"name":"sync_draft_to_wechat","arguments":{}}}'
```

试用或商务合作：961589511@qq.com
