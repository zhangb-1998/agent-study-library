# Hermes 第二阶段：CodeBuddy 本地反向代理

## 目标

将 CodeBuddy 官方 Agent SDK 包装为本机 OpenAI 兼容接口，让 Hermes 通过 HTTP 使用 CodeBuddy 内置模型。

```text
Hermes
  → POST http://127.0.0.1:8787/v1/chat/completions
  → Hermes CodeBuddy Proxy
  → @tencent-ai/agent-sdk
  → CodeBuddy 内置模型
```

这不是抓取或仿冒 CodeBuddy IDE 内部接口，而是基于官方 SDK 的本地适配层。

## 安全边界

- 仅监听 `127.0.0.1`，不对局域网或公网开放。
- SDK `tools: []`，禁用所有内置工具。
- 使用 `permissionMode: default`，不使用 `bypassPermissions`。
- `persistSession: false`，代理请求不写入 CodeBuddy 本地会话记录。
- API Key 只放 `.env`，不提交到 Git。
- 可选 `HERMES_PROXY_API_KEY` 为本机代理增加 Bearer 鉴权。

## 认证

优先复用本机 CodeBuddy 已登录状态。如果未登录或需要指定凭据，在 `.env` 配置：

```dotenv
CODEBUDDY_API_KEY=你的CodeBuddy密钥
CODEBUDDY_INTERNET_ENVIRONMENT=internal
```

中国版使用 `internal`。API Key 从 CodeBuddy 中国版个人密钥页面获取。不要把真实密钥写进学习笔记或发送给无关人员。

## 启动代理

```bash
cd C:/wamp/www/..OTHER/study/Hermes
npm run proxy
```

健康检查：

```bash
curl http://127.0.0.1:8787/health
```

预期：

```json
{"status":"ok","provider":"codebuddy"}
```

## 给 Hermes 配置代理

在 `Hermes/.env` 中设置：

```dotenv
LLM_PROVIDER=openai-compatible
LLM_BASE_URL=http://127.0.0.1:8787/v1
LLM_API_KEY=
LLM_MODEL=Kimi-K3.1-Pro
CODEBUDDY_INTERNET_ENVIRONMENT=internal
CODEBUDDY_MODEL=Kimi-K3.1-Pro
HERMES_PROXY_PORT=8787
```

`LLM_MODEL` 按 CodeBuddy 模型列表中的可用模型填写。模型可用性和计费以 CodeBuddy 当前页面为准，代理不硬编码模型清单。

如果设置 `HERMES_PROXY_API_KEY`，则 `LLM_API_KEY` 必须填写相同值；未设置时，本机代理不校验 Bearer Token。

## 独立测试

```bash
curl http://127.0.0.1:8787/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{"model":"Kimi-K3.1-Pro","messages":[{"role":"user","content":"只回复：Hermes 代理成功"}],"stream":false}'
```

流式（SSE）：

```bash
curl -N http://127.0.0.1:8787/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{"model":"Kimi-K3.1-Pro","messages":[{"role":"user","content":"数到三"}],"stream":true}'
```

再启动 Hermes：

```bash
npm run dev
```

## 流式转发

`stream: true` 时，代理会开启 SDK 的 `includePartialMessages`，把增量事件映射为 OpenAI 兼容 SSE chunk：

| SDK 事件 | SSE chunk |
|---|---|
| `content_block_delta` / `text_delta` | `choices[0].delta.content` |
| `content_block_delta` / `thinking_delta` | `choices[0].delta.reasoning_content` |
| 结束 | `finish_reason: "stop"` + `data: [DONE]` |
| 执行失败 | `data: {"error":{...}}` + `data: [DONE]` |

- 上游不产增量事件时退化为整块转发，客户端仍然拿到流。
- 客户端断开（fetch abort）会通过 `AbortController` 中止上游 SDK 查询——桌面端的「停止生成」可以贯穿到 CodeBuddy。
- 代理以 `createProxyServer(askCodeBuddy?)` 工厂组织，SDK 依赖可注入，`proxy.test.ts` 用假流测协议转换，不依赖真实登录态。

## 当前限制

- 只接受字符串文本消息，不支持图片和工具调用协议。
- 多轮消息会转换为带角色标签的提示词，不是 CodeBuddy 原生会话续接。
- SDK 调用需要本机 CodeBuddy 运行环境以及有效登录状态或 API Key。
- 后续再增加原生 session 映射和用量统计。
