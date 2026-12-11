# Hermes 第四阶段：工具调用与权限审批

## 目标

让 Hermes 从"会聊天的循环"升级为真正的 Harness：模型可以请求调用工具，
工具执行前必须经过用户审批，执行结果回传模型继续推理。

```text
用户提问
  → HermesAgent.ask()
  → LLMClient.chat(messages, { tools })
  → 模型返回 toolCalls
  → requestPermission 审批（CLI 问询 / 桌面端审批卡片）
  → Tool.execute()
  → 结果作为 tool 消息进入历史
  → 再次请求模型 …… 直到模型给出最终文本回答
```

## 分层结构

| 层 | 文件 | 职责 |
|---|---|---|
| 工具接口 | `src/tools/types.ts` | `Tool`：定义 + 执行，错误由 Agent 兜底 |
| GitHub 工具 | `src/tools/github.ts` | 5 个只读工具，全部 GET 请求，可选 `GITHUB_TOKEN` |
| 协议模型 | `src/llm/types.ts` | `ChatMessage` 增加 tool 角色、`ChatResponse` 携带 `toolCalls` |
| OpenAI 适配 | `src/llm/openai-compatible.ts` | `tools`/`tool_calls`/`role:"tool"` 翻译，流式分片累积 |
| Anthropic 适配 | `src/llm/anthropic.ts` | `input_schema`/`tool_use`/`tool_result` 翻译，多条结果合并为一条 user |
| Agent 循环 | `src/agent/agent.ts` | 审批 → 执行 → 回传，轮次上限、回滚、事件流 |
| 审批 UI | 桌面端 / CLI | 渲染层审批卡片；CLI 终端问询 (y/n) |

## GitHub 工具清单

- `github_search_repositories`：按关键词搜索仓库
- `github_get_repo`：仓库详情
- `github_list_issues`：列出 issue
- `github_get_issue`：issue 详情
- `github_read_file`：读取文本文件（base64 解码）

只读属性由构造保证：所有请求都是 GET，工具层没有写路径。
每个工具 30 秒超时，结果截断到 6000 字符防止历史膨胀。

## 权限审批（桌面端）

```text
Agent → requestPermission(call)
  → 主进程发 permission_request 事件（走 stream 通道）
  → 渲染层弹出审批卡片（允许 / 拒绝）
  → ipcRenderer.invoke(permissionResponse)
  → 主进程 resolve 审批 Promise
```

- 未在 120 秒内回应 → 自动拒绝。
- 未配置审批回调 → 一律拒绝（安全默认值）。
- 点击「停止」→ 待审批请求立即按拒绝结算，中止信号同时传出。
- 拒绝不是错误：拒绝结果会回传模型，模型可以改用文字回答。

## 本阶段需要理解的概念

- Agent = LLM + 工具 + 循环。工具调用是模型"伸手"，Harness 决定给不给。
- 权限审批是 Harness 的核心安全边界：执行权在用户手里，不在模型手里。
- 工具失败不中断会话：错误文本回传模型，让模型自行解释或换路径。
- 统一内部消息模型 + 各适配器翻译：业务代码不感知 OpenAI/Anthropic 协议差异。
- 历史裁剪必须对齐 user 边界，否则 assistant(toolCalls) 与 tool 结果被拆散会导致上游协议报错。
- 回滚语义升级：本轮所有消息（含工具消息）一起回滚，保持会话可重试。

## 已知限制

- CodeBuddy 代理路径不转发 tools 字段，经代理使用时模型不会发起工具调用。
- 工具结果只进短期会话历史，没有结构化存储。
- 审批粒度是单次调用，没有"本会话始终允许此工具"。

## 下一阶段

- 会话持久化与多会话管理。
- 工具结果的结构化渲染（issue 列表卡片化）。
- 「本会话始终允许」的审批粒度。
