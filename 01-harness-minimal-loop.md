# Hermes 第一阶段：最小 Harness 闭环

## 目标

先跑通「输入 → Agent → 模型适配层 → 输出」，不急着接飞书、GitHub 或复杂 UI。

## 当前结构

```text
CLI 输入
  → HermesAgent
    → 组装 system prompt 与会话历史
    → LLMClient.chat()
      → MockLLM 或 OpenAICompatibleLLM
    → 保存本轮回答
  → CLI 输出
```

## 各层职责

| 层 | 文件 | 职责 |
|---|---|---|
| 入口 | `src/index.ts` | 读取输入、打印结果、处理 `/reset` 和 `/exit` |
| Agent | `src/agent/agent.ts` | 维护短期会话、组织消息、执行失败回滚 |
| 配置 | `src/config/env.ts` | 读取并校验环境变量 |
| 模型接口 | `src/llm/types.ts` | 约束不同模型提供方的统一调用方式 |
| Mock 模型 | `src/llm/mock.ts` | 无 API Key 时验证程序链路 |
| 真实模型 | `src/llm/openai-compatible.ts` | 调用 OpenAI 兼容的 Chat Completions API |

## 运行

```bash
cd C:/wamp/www/..OTHER/study/Hermes
npm install
npm run dev
```

也可以使用 `pnpm install` 和 `pnpm dev`。当前机器的 pnpm 安装被沙箱安全策略拦截，因此首次初始化改用 npm。

默认使用 Mock，不会请求外部模型，也不会产生费用。

## 切换真实模型

复制 `.env.example` 为 `.env`，填写：

```dotenv
LLM_PROVIDER=openai-compatible
LLM_BASE_URL=https://api.deepseek.com/v1
LLM_API_KEY=你的密钥
LLM_MODEL=deepseek-chat
```

`.env` 已被 Git 忽略，不要提交密钥。

## 本阶段需要理解的概念

- LLM 只负责根据消息生成下一段文本。
- Harness 是模型外部的执行环境，负责状态、工具、权限、错误处理和反馈。
- 当前 `HermesAgent` 保存的是短期会话历史，不是长期记忆。
- `LLMClient` 是适配器接口，可以避免业务代码绑定某一家模型。
- 当前还没有工具调用，因此它只是最小 Agent 主循环，不是完整 Harness。

## 下一阶段

接入飞书机器人：将 CLI 输入替换为飞书消息事件，再将 Agent 回复发送回飞书。飞书接入完成后再增加 GitHub 只读工具，避免一次引入过多故障点。
