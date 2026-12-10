# AI Agent Questions

本仓库整理并归档了 **码良 ([@cxjwin](https://x.com/cxjwin))** 撰写的 **AI Agent 高频技术题详解** 系列文章。该系列基于一线大厂与互联网公司的真实复盘帖（涵盖 Agent、AI 全栈、后端、前端、测开等方向），系统拆解了从 RAG、工具调用、上下文与记忆管理，到稳定性、安全、评测及系统设计的核心工程问题与高频追问。

> **收录说明**：原系列高频专题目录共 29 题，当前仓库已收录 **28 篇**（编号 `01`–`24`、`26`–`29`，暂缺第 `25` 题），文章发布日期跨度为 `2026-10-19` 至 `2026-11-19`。

---

## 按主题分类导读

### 1. 基础概念与架构选型
- [21. 怎么理解 Agent：它和一次大模型调用差在哪](./cxjwin-agent-21-agent.md)
- [23. Workflow 和 Agent 怎么选：哪些步骤写死，哪些交给模型](./cxjwin-agent-23-workflow-agent.md)
- [09. Harness、Agent Loop、Runtime 是什么，怎么搭](./cxjwin-agent-09-harness-agent-loop-runtime.md)
- [14. ReAct 和 Plan-and-Execute：原理、缺点、怎么选](./cxjwin-agent-14-react-plan-and-execute.md)
- [10. LangGraph、LangChain：为什么用，为什么不用](./cxjwin-agent-10-langgraph-langchain.md)
- [03. 为什么要多 Agent：怎么拆、怎么通信、结果谁汇总](./cxjwin-agent-03-agent.md)
- [29. 从零设计一个 Agent：场景题按什么顺序答](./cxjwin-agent-29-agent.md)

### 2. 工具调用与扩展生态（Function Calling / MCP / Skill）
- [27. Function Calling 的原理：模型怎么决定调哪个工具](./cxjwin-agent-27-function-calling.md)
- [18. MCP 原理和传输协议：一次工具调用是怎么走的](./cxjwin-agent-18-mcp.md)
- [07. Skill、MCP、Function Calling 的边界：有了 MCP 为什么还要 Skill](./cxjwin-agent-07-skill-mcp-function-calling-mcp-skill.md)
- [08. Skill 怎么设计：由什么组成、怎么按需加载](./cxjwin-agent-08-skill.md)
- [24. 工具很多怎么选对：二十个和两百个是两种问题](./cxjwin-agent-24.md)
- [17. 意图识别和路由：怎么分、交给谁、分错了怎么办](./cxjwin-agent-17.md)

### 3. RAG、上下文与记忆管理
- [01. 讲讲你的 RAG 链路](./cxjwin-agent-01-rag.md)
- [15. RAG 效果差、召回不准，从哪排查](./cxjwin-agent-15-rag.md)
- [05. 上下文太长怎么办：压缩策略、上下文管理](./cxjwin-agent-05.md)
- [06. 记忆怎么设计：分几层、记什么、怎么取、怎么忘](./cxjwin-agent-06.md)

### 4. 提示词、结构化输出与幻觉控制
- [26. System Prompt 怎么设计、怎么调：从一版退款客服提示词改起](./cxjwin-agent-26-system-prompt.md)
- [22. 结构化输出：JSON 怎么稳住](./cxjwin-agent-22-json.md)
- [19. 幻觉怎么减少：给依据、定流程、核结果](./cxjwin-agent-19.md)

### 5. 稳定性、性能、成本与安全
- [11. 工具调用失败、超时、参数出错怎么处理](./cxjwin-agent-11.md)
- [28. 死循环怎么防：没到步数上限，怎么发现它在转圈](./cxjwin-agent-28.md)
- [16. 流式输出、延迟、并发：怎么流、慢在哪、并发怎么控](./cxjwin-agent-16.md)
- [12. Token 成本怎么控，缓存命中率为什么不同](./cxjwin-agent-12-token.md)
- [20. Agent 安全：注入、越权和沙箱，防线放在哪一层](./cxjwin-agent-20-agent.md)

### 6. 评测、排障与工程实践
- [04. Agent 效果怎么评测：评测集怎么建、指标怎么定、怎么证明变好了](./cxjwin-agent-04-agent.md)
- [13. bad case 怎么定位、怎么回流](./cxjwin-agent-13-bad-case.md)
- [02. 平时用哪些 AI Coding 工具，怎么用](./cxjwin-agent-02-ai-coding.md)

---

## 完整专题目录目录

| 编号 | 题目 | 核心要点 | 发布日期 | 原文 |
| :---: | :--- | :--- | :---: | :---: |
| 01 | [讲讲你的 RAG 链路](./cxjwin-agent-01-rag.md) | 离线/在线全链路、切片、检索、重排与取舍 | 2026-10-19 | [X](https://x.com/cxjwin/status/2112056767702286396) |
| 02 | [平时用哪些 AI Coding 工具，怎么用](./cxjwin-agent-02-ai-coding.md) | 人机协作分工、研发流程与工程落地 | 2026-10-21 | [X](https://x.com/cxjwin/status/2112697288787403134) |
| 03 | [为什么要多 Agent：怎么拆、怎么通信、结果谁汇总](./cxjwin-agent-03-agent.md) | 单/多 Agent 权衡、任务拆分、通信与汇总 | 2026-10-23 | [X](https://x.com/cxjwin/status/2113503891174420770) |
| 04 | [Agent 效果怎么评测：评测集怎么建、指标怎么定、怎么证明变好了](./cxjwin-agent-04-agent.md) | 评测集构建、基线对比、离线与线上一致性 | 2026-10-25 | [X](https://x.com/cxjwin/status/2114176760539697490) |
| 05 | [上下文太长怎么办：压缩策略、上下文管理](./cxjwin-agent-05.md) | 摘要触发时机、保留策略、边界恢复 | 2026-10-26 | [X](https://x.com/cxjwin/status/2114578501588398239) |
| 06 | [记忆怎么设计：分几层、记什么、怎么取、怎么忘](./cxjwin-agent-06.md) | 长短期记忆分层、提取、冲突解决与遗忘 | 2026-10-27 | [X](https://x.com/cxjwin/status/2114948576157794344) |
| 07 | [Skill、MCP、Function Calling 的边界：有了 MCP 为什么还要 Skill](./cxjwin-agent-07-skill-mcp-function-calling-mcp-skill.md) | 三者定位边界与项目组合方式 | 2026-10-27 | [X](https://x.com/cxjwin/status/2115229460459069543) |
| 08 | [Skill 怎么设计：由什么组成、怎么按需加载](./cxjwin-agent-08-skill.md) | 发现与按需加载、上下文位置与 Prefix Cache | 2026-10-30 | [X](https://x.com/cxjwin/status/2116171741504602363) |
| 09 | [Harness、Agent Loop、Runtime 是什么，怎么搭](./cxjwin-agent-09-harness-agent-loop-runtime.md) | Agent 基础设施分层、循环与沙箱生命周期 | 2026-11-01 | [X](https://x.com/cxjwin/status/2116824170621501625) |
| 10 | [LangGraph、LangChain：为什么用，为什么不用](./cxjwin-agent-10-langgraph-langchain.md) | 框架演进、核心组件、自研与框架取舍 | 2026-11-01 | [X](https://x.com/cxjwin/status/2117040468005671384) |
| 11 | [工具调用失败、超时、参数出错怎么处理](./cxjwin-agent-11.md) | 异常分类、重试策略、超时与幂等性保障 | 2026-11-03 | [X](https://x.com/cxjwin/status/2117430813214298597) |
| 12 | [Token 成本怎么控，缓存命中率为什么不同](./cxjwin-agent-12-token.md) | KV/Prefix Cache 优化、并发预算控制 | 2026-11-04 | [X](https://x.com/cxjwin/status/2117784212170592720) |
| 13 | [bad case 怎么定位、怎么回流](./cxjwin-agent-13-bad-case.md) | 可观测性、归因排查、负反馈与回归评测集 | 2026-11-04 | [X](https://x.com/cxjwin/status/2118121293564531018) |
| 14 | [ReAct 和 Plan-and-Execute：原理、缺点、怎么选](./cxjwin-agent-14-react-plan-and-execute.md) | 规划范式对比、适用场景与重规划触发 | 2026-11-05 | [X](https://x.com/cxjwin/status/2118394882859700540) |
| 15 | [RAG 效果差、召回不准，从哪排查](./cxjwin-agent-15-rag.md) | 分层定位方法、检索优化与知识冲突处理 | 2026-10-20 | [X](https://x.com/cxjwin/status/2112335151825035636) |
| 16 | [流式输出、延迟、并发：怎么流、慢在哪、并发怎么控](./cxjwin-agent-16.md) | SSE 断线重连、半包 JSON、端到端时延拆解 | 2026-11-07 | [X](https://x.com/cxjwin/status/2119001816411382213) |
| 17 | [意图识别和路由：怎么分、交给谁、分错了怎么办](./cxjwin-agent-17.md) | 多意图处理、路由量化指标与纠偏机制 | 2026-11-08 | [X](https://x.com/cxjwin/status/2119425474090999808) |
| 18 | [MCP 原理和传输协议：一次工具调用是怎么走的](./cxjwin-agent-18-mcp.md) | stdio 与 Streamable HTTP、进度通知与调用链 | 2026-11-09 | [X](https://x.com/cxjwin/status/2119930804499615961) |
| 19 | [幻觉怎么减少：给依据、定流程、核结果](./cxjwin-agent-19.md) | 事实依据约束、确定性逻辑剥离与结果校验 | 2026-11-11 | [X](https://x.com/cxjwin/status/2120360725743063321) |
| 20 | [Agent 安全：注入、越权和沙箱，防线放在哪一层](./cxjwin-agent-20-agent.md) | 提示词注入、读写鉴权、人工确认与沙箱隔离 | 2026-11-11 | [X](https://x.com/cxjwin/status/2120563527224348728) |
| 21 | [怎么理解 Agent：它和一次大模型调用差在哪](./cxjwin-agent-21-agent.md) | 模型与代码职责边界、多步自主决策 | 2026-11-12 | [X](https://x.com/cxjwin/status/2120912392037241132) |
| 22 | [结构化输出：JSON 怎么稳住](./cxjwin-agent-22-json.md) | 严格模式、解析容错与业务字段校验 | 2026-11-13 | [X](https://x.com/cxjwin/status/2121219133354443197) |
| 23 | [Workflow 和 Agent 怎么选：哪些步骤写死，哪些交给模型](./cxjwin-agent-23-workflow-agent.md) | 固定流程与自主决策的边界划分 | 2026-11-14 | [X](https://x.com/cxjwin/status/2121443670566322342) |
| 24 | [工具很多怎么选对：二十个和两百个是两种问题](./cxjwin-agent-24.md) | 大规模工具检索、上下文压缩与命中率保障 | 2026-11-15 | [X](https://x.com/cxjwin/status/2121798967440871436) |
| 26 | [System Prompt 怎么设计、怎么调：从一版退款客服提示词改起](./cxjwin-agent-26-system-prompt.md) | 约束设计、异常处理、Few-shot 与迭代方法 | 2026-11-16 | [X](https://x.com/cxjwin/status/2122169412467785875) |
| 27 | [Function Calling 的原理：模型怎么决定调哪个工具](./cxjwin-agent-27-function-calling.md) | 工具描述、参数生成、宿主执行与结果回传 | 2026-11-17 | [X](https://x.com/cxjwin/status/2122686056957129140) |
| 28 | [死循环怎么防：没到步数上限，怎么发现它在转圈](./cxjwin-agent-28.md) | 循环检测、合理重试与死循环区分及熔断 | 2026-11-18 | [X](https://x.com/cxjwin/status/2122935605479063873) |
| 29 | [从零设计一个 Agent：场景题按什么顺序答](./cxjwin-agent-29-agent.md) | 需求澄清、架构决策、评测与 MVP 落地顺序 | 2026-11-19 | [X](https://x.com/cxjwin/status/2123379890947002651) |

---

## 推荐阅读路线

1. **核心基本盘（基础核心）**：`01`（RAG 链路）→ `02`（AI Coding）→ `21`（Agent 本质）→ `23`（Workflow vs Agent）→ `27`（Function Calling）→ `07` / `08`（MCP & Skill）
2. **进阶工程能力（进阶工程）**：`05`（上下文管理）→ `06`（记忆系统）→ `09`（Harness/Runtime）→ `11`（工具容错）→ `12`（Token 成本与缓存）→ `16`（流式与延迟）→ `20`（安全防线）
3. **质量闭环与系统设计（系统设计）**：`04`（评测体系）→ `13`（bad case 回流）→ `15`（RAG 排障）→ `19`（幻觉控制）→ `03`（多 Agent）→ `29`（从零设计 Agent）

## 版权与致谢

- 所有文章内容均源自作者 **码良 ([@cxjwin](https://x.com/cxjwin))** 在 X (Twitter) 发布的公开技术文章，版权归原作者所有。
- 本仓库仅用于个人学习与查阅整理，欢迎前往原作者主页获取最新更新。
