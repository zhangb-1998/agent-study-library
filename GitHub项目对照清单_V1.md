# GitHub 项目对照清单 V1

> 与资料库 9 个 Agent 项目案例对照的 GitHub 真实项目。star 数为 2026-10-30 抓取值。
> 已浅克隆到本地 `github-refs/`（depth 1，不要历史只要代码）。

---

## 一、资料库案例 ↔ GitHub 项目对照

| 资料库案例 | GitHub 对应 | star | 学什么 |
|---|---|---|---|
| 金融分析 Agent | **TauricResearch/TradingAgents** | 118k | 多角色辩论式决策：分析师/研究员/交易员/风控各司其职再合议 |
| （A股本土化） | TradingAgents-CN / TradingAgents-astock | 32k / 3.8k | 同一架构改造成本地业务——学"怎么把开源改成自己的项目" |
| AI论文写作系统 | **stanford-oval/storm** | 31k | 多视角提问 + 大纲驱动的知识策展，成稿带引用 |
| （同类） | assafelovic/gpt-researcher | 30k | 规划→检索→提炼→成文的完整研究 pipeline |
| 电商智能客服 | langgraph 官方 customer-support 示例 | 44k（仓库） | 状态机编排 + 人工接管（human-in-the-loop），客服场景的标准答案 |
| 游戏测试 Agent | MineDojo/Voyager | 7.3k | 技能库自增长：把学到的代码存成可复用技能，课程学习思想 |
| （NPC/记忆） | a16z-infra/ai-town | 10.7k | 记忆流 + 关系演化，斯坦福小镇的可部署起步包 |
| 智能舆情监控 | 无强者（搜索结果均为 <50 star 小项目） | - | 用 LightRAG + 定时任务 + 报告生成自建，本身就是好练习 |
| 法律咨询 Agent | 开源领域弱（头部 Harvey 闭源） | - | 学 RAG + 引用溯源思路即可 |
| 旅行规划 / 面试模拟 / 财务报销 | 开源多为教程级 | - | 资料库案例已够用，不必外求 |

## 二、框架层对照（资料库知识板块 ↔ GitHub）

| 资料库板块 | GitHub 项目 | star | 定位 |
|---|---|---|---|
| LangChain & LangGraph | **langchain-ai/langgraph** | 44k | 工作流编排事实标准，状态机 + checkpoint |
| （OpenAI 生态） | openai/openai-agents-python | 30k | 官方轻量 SDK，Agent/Handoff/Guardrail 抽象最干净 |
| CrewAI | crewAIInc/crewAI | 60k | 角色扮演式多智能体编排 |
| 多智能体软件公司 | OpenBMB/ChatDev | 35k | SOP 驱动的多 Agent 协作（MetaGPT 71k 同类） |
| RAG 进阶 | HKUDS/LightRAG | 40k | 图谱 RAG 的轻量实现，EMNLP 2025 |
| （重量级） | microsoft/graphrag | 36k | 微软图谱 RAG，社区摘要思路 |
| Agent 记忆/规划经典 | **joonspk-research/generative_agents** | 22k | 斯坦福小镇论文原实现：记忆流/反思/规划，所有 Agent 记忆设计的源头 |
| 综合参考 | OpenHands/OpenHands | 92k | 产品级 AI 软件工程 Agent，看工程化程度 |

## 三、已拉到本地（github-refs/）与阅读顺序

1. **openai-agents-python**（最轻）→ 1-2 天读透 4 个核心抽象：Agent、Handoff、Guardrail、Session
2. **langgraph** → 对照资料库《LangChain & LangGraph》篇，重点看 state graph 和 checkpoint
3. **generative_agents** → 论文级经典，只看 memory stream / reflection / planning 三段实现
4. **TradingAgents** → 多角色辩论架构，对照资料库《金融分析 Agent》看两版差异
5. **storm 或 gpt-researcher**（二选一精读）→ 研究 pipeline 怎么拆阶段
6. **LightRAG** → 图谱 RAG，对照资料库 RAG 进阶篇
7. **ChatDev** → SOP 多智能体，当拓展阅读

## 四、忠告

- star 是热度不是质量；判断工程价值看 issue 活跃度、提交频率、代码目录结构
- 不要囤着全读。按"当前在学哪块"选一个，读完写一段笔记再换下一个
- 本地是浅克隆，需要完整历史时 `git fetch --unshallow`
- TradingAgents 数据存疑提示：118k star 异常高，浏览代码时以架构设计为准，勿迷信
