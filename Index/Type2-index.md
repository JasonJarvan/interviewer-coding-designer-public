# Type 2 题库索引 · 30 分钟「模糊需求 → 架构设计」（AI 生成题）

> **标准**：`Templates/Type2-标准.md`。每题 = 极简 `README.md`(候选人) + `面试官-评分卡.md`(含 QA 对) + `面试官-系统全量信息.md`(subagent 调研)。
> **防 oneshot**：需求极简、开放，候选人须自己澄清 + 设计；题面**不给**子目标/架构提示/评分点。
> **面试用法**：30 分钟一道，**由面试官/skill 按岗位维度选 1 道**（不给候选人选择空间）。前 ~8min 看澄清沟通 → ~18min 看用 AI 产出架构 → ~4min 讲清关键决策。评分用各题 `面试官-评分卡.md`（常见错误答案/正确方向/进阶追问/锚点）。

## 核心题（每维度一道）
| 维度 | 题目 | 目录 | 题眼（正确方向，勿告诉候选人） |
|---|---|---|---|
| **Agent 开发**（及格线） | 客服画像 Agent | `QuestionPool/AI-Generated/Agent-客服画像/` | 持续维护用户画像 ≠ 总结历史 |
| **云平台**（加分项） | 多租户隔离 | `QuestionPool/AI-Generated/云平台-多租户隔离/` | 隔离纵向贯穿每一层 + 默认拒绝 |
| **全栈**（及格线） | Next.js 流式对话 | `QuestionPool/AI-Generated/全栈-Nextjs流式/` | 复用现有约定 + 正确流式/中断处理 |

## 按岗位选题（skill 自动选 1 道）
- 岗位偏 **Agent** → 客服画像；偏 **全栈** → Next.js 流式；考 **加分项** → 多租户隔离。
- 一般策略：先用「及格线维度」的题（Agent→客服画像 / 全栈→Next.js流式）保底，若还有时间再用「多租户隔离」探加分项。30 分钟通常只够一道。

## 扩展池（`QuestionPool/AI-Generated/扩展池/`，旧详细格式，**未升级到新标准**）
作为各维度的备选变体，想换花样时启用——启用前需按 `Templates/Type2-标准.md` 补「QA 对 + 系统全量信息」并把 README 改极简。
- **平台变体**：题5 计量配额 / P1 插件扩展 / P2 事件投递★ / P3 版本化灰度 / P4 沙箱隔离★ / P5 SDK 契约
- **Agent/应用变体**：题3 模糊 RAG / 题8 工具 DSL 协议

## 配套
- `Templates/Type2-标准.md` —— 出题标准（照此做新题）。
- `Templates/ai-coding-出题prompt.md` —— 把任一题交给另一个 AI 生成完整出题包。
- `Research/ai-coding-研究来源.md`、`Research/` —— 方法论与 oneshot 实验记录。
- Type 1（长时 take-home）见 `Type1-index.md`。
