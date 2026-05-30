# Multi-Agent Systems 学习笔记

> 整理自一次关于 Hervald、多 agent 编排、持久化机制的深度讨论

---

## 1. Hervald 是什么

**GitHub**: [NickGuAI/Hervald](https://github.com/NickGuAI/Hervald)  
**定位**: Agent Orchestration OS（agent 编排操作系统）  
**技术栈**: TypeScript，pnpm monorepo  
**主页**: https://hervald.gehirn.ai

核心理念：不是"与单个 chatbot 对话"，而是"一支运行在你自己机器上、有持久记忆、受审批系统管控的 agent 舰队"。

### 内置 Commander 角色
| Commander | 职责 |
|-----------|------|
| Asina | 工程 EM：issue 分诊、代码调查、review、发布跟踪 |
| Einstein | 研究分析师：网络研究、知识搜索、报告生成 |
| Alfred | 通用助手：会议准备、日程、收件箱处理 |

---

## 2. 多 Agent OS vs Claude Code 子 Agent

| 维度 | Claude Code 子 agent | 多 agent OS（Hervald）|
|------|---------------------|----------------------|
| 人类在环方式 | 同步，必须在场 | 异步，定义规则后离开 |
| 记忆持久性 | 会话结束即消失 | 跨 session 持久记忆 |
| 基础设施边界 | 单机、单进程 | 多机（SSH/Tailscale），持久进程 |
| 任务时间跨度 | 小时级（单 session）| 天/周级（跨 session）|

**一句话**：子 agent 是"计算的并行化"（临时工），多 agent OS 是"组织的持久化"（持久团队）。

---

## 3. 三种编排主体

| 编排类型 | 决策者 | 代表 |
|---------|--------|------|
| **Human orchestration** | 人类 | 普通对话，你决定下一步 |
| **Code orchestration** | 确定性脚本 | LangGraph、Claude Code Workflow |
| **AI orchestration** | AI agent 自主决策 | Hervald Commander、OpenAI Agents SDK |

### 适用层级

这个区分在每一层都存在，不只是多 agent：

- **Agent 之间**：谁决定派哪个 agent？
- **Agent 内部（工具调用序列）**：谁决定先 grep 还是先 read？
- **单次回复**：Claude 决定是否调用工具

> **已解决的层级**：单 agent 内部工具调用序列 → AI 编排已是默认（agentic mode、goal mode 等）  
> **仍有争议的层级**：多个 agent 之间的协调

---

## 4. 五条设计路线

### 路线 1：确定性图编排（Deterministic Graph）
- **代表**：LangGraph（Harrison Chase）
- 你定义有向图，节点是 agent/函数，边是确定性转移
- **优点**：可预测、可调试、生产最成熟
- **现状**：企业采用率最高，2026 年初 GitHub stars 超过 CrewAI

### 路线 2：动态 Handoff（Dynamic Handoff）
- **代表**：OpenAI Agents SDK（2025年3月）/ Swarm（2024年10月，实验版）
- Agent 运行时自己决定把控制权转交给谁
- **优点**：灵活，适合开放式任务
- **缺点**：不可预测，生产落地有挑战

### 路线 3：角色化协作（Role-based Crew）
- **代表**：CrewAI（João Moura）
- 定义角色和目标，agents 像团队一样协作
- **优点**：学习曲线最低，20 行代码即可启动
- **缺点**：生产可靠性不如 LangGraph

### 路线 4：Actor 模型 / 事件驱动
- **代表**：Microsoft AutoGen → AG2（2026年4月 v1.0）
- 每个 agent 是独立 actor，通过消息传递通信，支持分布式
- **现状**：学术影响力大，AutoGen 进入维护模式，AG2 接棒

### 路线 5：简单可组合（Simple & Composable）
- **代表**：Anthropic 官方文档《Building Effective Agents》
- 优先最简单模式，只有能证明效果提升时才加复杂度
- **官方原话**："Don't add agentic complexity unless it demonstrably improves outcomes."

### 各公司立场
| 公司 | 路线倾向 | 核心赌注 |
|------|---------|---------|
| Anthropic | 路线5 + 开放标准（MCP、Agent Skills）| 简单模式 + 生态基础设施 |
| OpenAI | 路线2（动态 handoff）| AI 自主决策，拥有完整平台栈 |
| Google | 路线1为主（ADK + LangGraph 合作）| 企业可靠性，human-in-loop |
| Microsoft | 路线4（actor 模型）| 分布式企业系统 |
| LangChain | 路线1（LangGraph）| 生产标准化 |

---

## 5. Handoff vs Subagent

### Handoff（接力棒）
```
Agent A 判断：这件事该 B 来做
→ 把完整对话历史交给 B，A 退出
→ B 接管，A 不再参与
```
- **控制权**：永久转交
- **结构**：扁平，peers 之间转交
- **类比**：转接电话

### Subagent（函数调用）
```
Agent A（保持控制权）
→ 派出 Agent B 做子任务
→ 等待 B 返回结果
→ A 拿到结果，继续往下走
```
- **控制权**：A 始终持有，B 做完返回
- **结构**：层级，parent/child
- **类比**：雇人帮我做，做完汇报给我

### Handoff 的限制
- Handoff 是**一对一**的，一个对话线程只能转给一个 agent
- **一对多**需要用 subagent / fan-out（`asyncio.gather` / `parallel()`）
- Swarm 是路线 2 的原型验证版（~1000 行代码），Agents SDK 是其生产化版本

### 实际组合方式
```
外层：Handoff 做路由（谁来负责）
内层：Subagent fan-out 做并行执行（多人同时干活）
```

---

## 6. 持久进程 vs 按需启动

| | 按需启动（ephemeral）| 持久进程（persistent）|
|--|---------------------|----------------------|
| 类比 | 叫外卖 | 家里有厨师 |
| 计算类比 | AWS Lambda（serverless）| 传统服务器进程 |
| 优点 | 不用时不占资源 | 响应快、有上下文、能处理长任务 |
| 缺点 | 冷启动开销、无状态 | 一直占资源 |
| 崩溃影响 | 无状态，直接重来 | 需要持久化机制 |

---

## 7. 崩溃恢复：快照 vs 事件日志

### Hervald 的四层存储

```
commanderRoot/{commander-id}/
  conversations/{id}.json     ← 层1：对话元数据（快照）
  .memory/
    working-memory.json       ← 层2：工作记忆（有损摘要）
    *.md                      ← 层3：长期记忆（Markdown）
  transcripts/                ← 层4：完整消息记录（保留30天）
```

**层1 - 对话元数据**：status、currentTask、lastHeartbeat 等状态字段，原子写入（tmp → rename）

**层2 - 工作记忆**：
- `activeHypothesis`：当前假设
- `filesInFocus`：最多 24 个关注文件
- `checkpoints`：最多 100 条摘要，每条最多 280 字符

**恢复方式**：重启后 context-builder 把四层内容注入 system prompt，agent 带着摘要继续——**不是重放，是注入摘要**。

**Heartbeat 机制**：每 15 分钟自动发送一条消息给 Commander，让其自我对齐任务状态。这是 Hervald 解决 drift 问题的方式。

### Anthropic Managed Agents 的事件日志

```
event #1: user_message    { content: "..." }
event #2: tool_call       { tool: "bash", args: "..." }
event #3: tool_result     { output: "..." }
event #4: model_response  { content: "..." }
...
```

**恢复方式**：`wake(sessionId)` 重放所有事件，精确还原到崩溃前状态。

### 对比总结

| | Hervald 快照 | Anthropic 事件日志 |
|--|-------------|-------------------|
| 存的是 | 当前状态 + 有损摘要 | 每一步发生的事 |
| 恢复方式 | 注入摘要重新开始 | 重放事件精确还原 |
| 信息损失 | 有（细节被压缩）| 无 |
| 存储大小 | 小 | 随时间线性增长 |
| 类比 | 每天写日记 | 全程录像 |

---

## 8. Anthropic Managed Agents 架构（Brain/Hands/Session）

核心创新：三层解耦，每层可独立失败和替换。

```
Brain   = Claude + harness（无状态推理）
Hands   = sandbox + 工具（执行环境）
Session = 事件日志（持久状态）
```

- **性能收益**：TTFT 降低 60%（中位数），P95 降低 90%+
- **弹性**：任何一层崩溃都可恢复，`wake(sessionId)` 从断点继续
- **安全**：Credentials 永远不到 sandbox 里

---

## 9. 关键判断框架

### 什么时候用多 agent？
- 任务可以真正并行化
- Context 太长装不下
- 需要跨 session 持久状态

### 什么时候不用？
- 顺序依赖很强的任务
- 一两个工具调用能搞定的事
- 需要实时看到每一步

### AI 编排 vs 代码编排选择
- 能预先设计流程 → 代码编排（更可靠、可调试）
- 开放式目标，无法预先枚举分支 → AI 编排（更灵活）

### 学习路径建议
1. **本周**：在 Claude Code 里用 Workflow/Agent tool 感受并行子 agent
2. **下周**：读 Anthropic Agent SDK 文档
3. **之后**：重读 Managed Agents 文章，此时架构决策才有感觉

---

## 参考资料

- [NickGuAI/Hervald](https://github.com/NickGuAI/Hervald) — Agent orchestration OS
- [Anthropic: Building Effective Agents](https://www.anthropic.com/research/building-effective-agents)
- [Anthropic: Managed Agents](https://www.anthropic.com/engineering/managed-agents)
- [Anthropic: Effective Harnesses for Long-running Agents](https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents)
- [Anthropic vs OpenAI vs Google Agent Strategy](https://www.mindstudio.ai/blog/anthropic-vs-openai-vs-google-agent-strategy)
