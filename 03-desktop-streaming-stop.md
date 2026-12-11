# Hermes 第三阶段：桌面端与流式输出

## 目标

把 CLI 输入替换为 Electron 桌面窗口，并让回答以流式打字机效果呈现，同时补齐"停止生成"能力。

```text
Renderer（React）
  → window.hermes.ask()
  → preload（contextBridge）
  → ipcRenderer.invoke
  → Main（HermesAgent + LLMClient）
  → 模型 SSE 流
  → 逐 delta 通过 IPC stream 通道回推
  → Renderer 拼接渲染
```

## 桌面端架构

| 层 | 文件 | 职责 |
|---|---|---|
| 主进程 | `src/main/index.ts` | 创建窗口、注册 IPC、持有 Agent 与 API Key |
| preload | `src/preload/index.ts` | 通过 `contextBridge` 暴露最小 API，管理 requestId |
| 共享协议 | `src/shared/desktop.ts` | IPC 通道名与类型，两端共用 |
| 渲染层 | `src/renderer/` | React 聊天界面、Markdown 渲染、思考面板 |

## 安全边界

- `contextIsolation: true`、`nodeIntegration: false`、`sandbox: true`。
- 模型请求和 API Key 只存在于主进程，渲染层拿不到。
- 新窗口一律 `deny`，外部链接交给系统浏览器打开。
- IPC 输入做长度与类型校验（单条消息 ≤ 32000 字符）。

## 流式管线

- `LLMClient.chat(messages, onStream?, signal?)`：有 `onStream` 时请求 SSE。
- OpenAI 兼容接口：`delta.reasoning_content` → thinking 事件，`delta.content` → text 事件。
- Anthropic Messages：`thinking_delta` → thinking，`text_delta` → text。
- 两种协议的 SSE 解析统一放在 `src/llm/sse.ts`（只认 `data:` 行），错误提示统一在 `src/llm/http-error.ts`。

## 停止生成

```text
Renderer 点击「停止」
  → preload.abort()（携带活动 requestId）
  → Main 查 Map<requestId, AbortController> 并 abort
  → fetch 中止 → agent.ask 抛错 → 历史回滚本轮
  → { ok: false, error: "已停止生成" }
```

- 超时信号与外部中止信号用 `AbortSignal.any` 合并（`src/llm/abort.ts`）。
- 停止语义与请求失败一致：本轮从会话历史移除；界面上已流出的内容保留展示。
- 注意：界面上保留的部分回答不会进入下一轮上下文。

## 运行

```bash
cd C:/wamp/www/..OTHER/study/Hermes
npm run desktop      # 开发模式（热重载）
npm run desktop:build
```

CLI 入口 `npm run dev` 与 CodeBuddy 代理 `npm run proxy` 保留不变。

## 本阶段需要理解的概念

- 流式输出是 Harness 的反馈通道：用户越早看到增量，越能及时纠偏。
- `onStream` 回调与返回值分离：delta 用于展示，完整回答才进入会话历史。
- AbortSignal 贯穿是"可控性"的基础：没有中断能力的 Harness 只能干等。
- contextBridge 是 Electron 的最小暴露面原则：暴露能力，而不是暴露 Node。

## 下一阶段

- ~~CodeBuddy 代理支持 SSE 流式转发~~（已完成，见 `02-codebuddy-local-proxy.md`；停止信号可贯穿到 CodeBuddy）。
- ~~工具调用（GitHub 只读工具起步）与权限审批 UI~~（已完成，见 `04-tools-and-permissions.md`）。
- 会话持久化与多会话管理。
