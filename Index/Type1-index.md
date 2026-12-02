# Type 1 题库索引 · 长时 take-home（公司真实题）

> **场景**：bring-home —— 1–2 小时自主完成，交付**可运行系统** + README + 测试，并记录如何用 AI。范例标准见 `QuestionPool/RealCompany/finalround_homework/FEATURE.zh.md`。
> **题源**：候选人真实遇到的公司题，每题在 `QuestionPool/RealCompany/<dir>/` 有参考解答，可当评分标尺。
> **面试用法**：按岗位维度选 1 道发给候选人带回；**回收后必做现场复盘**（让其讲清任意一行 / 当场改需求）以防 AI 代笔。

## 题目（按维度标签）
| 题 | 维度标签 | 时长·形式 | 交付物 | 参考解答 |
|---|---|---|---|---|
| **finalround · 记忆系统** ★ | Agent / 记忆 · 抽象 | 2h take-home | 可运行+README+测试+演示 | `QuestionPool/RealCompany/finalround_homework/` |
| **Chatail · 选品调研 Agent** | Agent / 多源并行 | 1h demo | 多源检索→分析→报告 | `QuestionPool/RealCompany/chatail/` |
| **Naive · RAG+Agent 流式问答** | Agent / RAG · 平台演进 | demo + RELEASE 设想 | RAG+Agent+SSE+引用 | `QuestionPool/RealCompany/naive/` |
| **光年 · NL2SQL + 记忆层** | Agent / 数据 · 全栈 | 1h demo | NL→SQL 执行 + 记忆分层 | `QuestionPool/RealCompany/stephen_homework/` |
| **Mithra · CRM 数据分析** | 数据 / LLM 应用 | HackerRank 限时 | 4 关递进 json | `QuestionPool/RealCompany/mithra_interview/` |
| **Nexad · 全栈流式 chat** | 全栈 / Agent | 全栈作业 | Next.js+FastAPI 流式 Agent | `QuestionPool/RealCompany/nexad-full-stack-assignment-JasonJarvan/` |
| **深至 · 症状分析（系统设计）** | Agent / 系统设计表达 | 设计题（不要求 demo） | 架构图 + 闭环设计文档 | `QuestionPool/RealCompany/ShenZhiKeJi/` |

> 已归档：美团会员系统（10min CRUD，过简、必被 oneshot）→ `archive/C8-美团会员系统/`。
> 非本批 AI Coding 题：`QuestionPool/RealCompany/Presence/`（传统笔试）、`rengongzhinengshiyanshi_interview.py`、`DaZhiHui/`（空）。

## 按岗位选题
- **Agent** → finalround（记忆抽象）/ chatail（多源并行）/ naive（RAG）。
- **全栈** → nexad。
- **数据/LLM 应用** → mithra。
- **系统设计表达**（偏架构沟通）→ 深至（也可当 30 分钟 Type2 设计题用）。

> Type 2（30 分钟设计题）见 `Type2-index.md`。
