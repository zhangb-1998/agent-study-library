# AI 学习路线与作品计划 V1（30 天 · 动手导向）

> 目标：1 个月内从"用过 AI"变成"能讲清楚、能演示、能交付"的 AI 应用/Agent 工程师。
> 原则：**每个知识点都配一个可演示产出**，面试时能打开电脑给人看。

---

## 一、能力地图（AI 应用工程师 6 大模块）

| 模块 | 要掌握到什么程度 | 产出物 |
|---|---|---|
| 1. LLM 应用层 | 流式、Function Calling、结构化输出、上下文管理、成本与延迟控制 | AI Chat 应用（已有） |
| 2. Context Engineering | 上下文窗口预算、裁剪与压缩、记忆分层（短期/长期/检索） | 带记忆的对话 Demo |
| 3. Tool Use & MCP | MCP 协议（tools / resources / prompts）、Server 开发、客户端接入 | **个人 MCP Server** |
| 4. Agent 架构 | Planner-Executor、ReAct、Tool Registry、错误恢复、人机协同 | **Agent Demo（多步任务）** |
| 5. Skill / Workflow 工程 | 把重复流程封装成可复用 Skill、编排多步工作流 | **定制 Skill 包** |
| 6. RAG & 评测 | 切片、向量检索、重排；Evals 指标与回归测试 | 个人知识库问答 + 评测集 |

---

## 二、四周计划

### W1（10/29 - 11/4）打地基 + 出简历
- [ ] 读通 MCP 协议规范（tools / resources / prompts / sampling 四件套）
- [ ] 手写一个最小 MCP Server（stdio，2-3 个 tools），接入客户端跑通
- [ ] 简历 V1 → 补信息 → V2
- [ ] 年度总结 V1 → 补数据 → V2
- 产出：可运行的 MCP Server、简历 V2

### W2（11/5 - 11/11）Agent 与上下文
- [ ] 实现 Planner + Tool Registry 的最小 Agent（不用框架，手写循环）
- [ ] 做记忆分层：短期会话 + 长期文件记忆 + 检索注入
- [ ] 给 Agent 接上自己的 MCP Server（闭环）
- 产出：Agent Demo（能完成"查飞书会议 → 生成周报"这类多步任务）

### W3（11/12 - 11/18）RAG + 评测 + 面试包装
- [ ] 个人知识库 RAG：把今年文档/笔记切片入库，做问答
- [ ] 建最小评测集：20 条 case，人工标注期望，跑通过率
- [ ] 把 AI 项目包装成 STAR 话术（每个项目 3 分钟能讲完）
- 产出：RAG Demo + 评测报告 + 面试话术卡

### W4（11/19 - 11/25）收尾与交付
- [ ] 作品集整理（GitHub README + 演示录屏）
- [ ] 离职交接文档
- [ ] 模拟面试 3 轮
- 产出：作品集仓库、交接文档

---

## 三、作品清单（面试可演示）

| # | 作品 | 技术要点 | 演示方式 |
|---|---|---|---|
| 1 | **career-assets MCP Server** | Node + MCP SDK，stdio，暴露求职资产与飞书数据 tools | 客户端里直接调用 |
| 2 | **Mini Agent** | 手写 ReAct 循环 + Tool Registry + 记忆分层 | 命令行跑一个多步任务 |
| 3 | **定制 Skill 包** | 求职/研发流程封装 | 触发一次完整流程 |
| 4 | AI Chat 应用 | 流式 + 本地持久化（已有） | 打开页面演示 |
| 5 | 个人知识库 RAG | 切片 + 检索 + 引用回显 | 提问并展示引用 |

---

## 四、高频面试考点（按优先级）

**必会**
1. MCP 是什么？为什么需要它？和 Function Calling 的区别
2. Agent 与 Workflow 的区别？什么时候不该用 Agent
3. 上下文爆炸怎么办？有哪些裁剪/压缩策略
4. Function Calling 的数据结构与错误处理
5. 如何评估一个 AI 应用做得好不好（Evals）

**加分**
6. ReAct / Plan-and-Execute 的实现细节
7. 多智能体协作的失败模式
8. RAG 检索质量差时怎么排查
9. 成本与延迟的工程优化
10. 幻觉的工程性抑制手段（约束、校验、引用回显）

---

## 五、学习资源建议

- MCP 官方规范与 SDK（modelcontextprotocol.io）
- Anthropic：Building Effective Agents（Agent 分类与选型）
- 12-Factor Agents（上下文工程实践原则）
- OpenAI / DeepSeek Function Calling 文档（动手跑通一遍）

---

## 六、本周就能做的 3 件事

1. 把手写 MCP Server 跑通（1 个晚上）
2. 补齐简历待补清单（1 小时）
3. 用飞书数据生成年度总结 V2（30 分钟）
