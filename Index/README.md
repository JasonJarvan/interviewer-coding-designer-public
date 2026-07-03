# 题库总索引（Start Here）

AI-Coding 面试题库的导航入口。考的是**候选人怎么用 AI 写代码/做设计**（任务拆解、喂上下文、验证、review diff、识别幻觉、保持 ownership），不是算法。

> 完整工作流见根目录 `SKILL.md`。**设计面试先确认时间** —— 时间直接决定题型。

## 第一步：按时间选题型

| 时间 | 题型 | 索引 | 形式 | 交付物 |
|---|---|---|---|---|
| **≥ 1–2h，带回/异步** | **Type 1** | [`Type1-index.md`](Type1-index.md) | 公司真实 take-home | 可运行系统 + README + 测试；**回收后必做现场复盘** |
| **~30min，现场共享屏幕** | **Type 2** | [`Type2-index.md`](Type2-index.md) | 模糊需求 → 架构设计 | 架构设计（不写代码） |

## 第二步：按岗位维度选 1 道（不给候选人选）

**Type 2 核心题（每维度一道）：**

| 维度 | 题目 | 目录 |
|---|---|---|
| Agent 开发（及格线） | 客服画像 Agent | `QuestionPool/AI-Generated/Agent-客服画像/` |
| 全栈（及格线） | Next.js 流式对话 | `QuestionPool/AI-Generated/全栈-Nextjs流式/` |
| 云平台（加分项） | 多租户隔离 | `QuestionPool/AI-Generated/云平台-多租户隔离/` |

- 想换花样 / 专项考平台 → 见 [`云平台选题卷.md`](云平台选题卷.md)（10 道平台变体菜单）。
- 扩展池（`QuestionPool/AI-Generated/扩展池/`）为旧格式备选，**按需升级**再用。

**Type 1 按维度**：Agent → finalround / chatail / naive；全栈 → nexad；数据/LLM → mithra；系统设计表达 → 深至。详见 [`Type1-index.md`](Type1-index.md)。

## 目录地图

```
interviewer-coding-designer/
├── SKILL.md          ← 工作流（怎么选题、出题、跑题、打分）
├── Index/            ← 你在这里：导航
│   ├── README.md            本文件
│   ├── Type1-index.md       take-home 题（按维度）
│   ├── Type2-index.md       30min 设计题（按维度）
│   └── 云平台选题卷.md       平台维度变体菜单
├── QuestionPool/     ← 题目本体
│   ├── AI-Generated/        Type 2（3 道核心 + 扩展池）
│   ├── RealCompany/         Type 1 公司真题 + 参考解答
│   └── archive/             已弃用（过简/易被 oneshot），勿用
├── Templates/        ← 怎么造一道题
│   ├── Type2-标准.md         Type 2 三文件标准
│   └── ai-coding-出题prompt.md  交给另一个 AI 生成完整出题包
└── Research/         ← 为什么这么设计
    ├── 题1-oneshot实验.md    防 AI 一把梭的实验与规则
    └── ai-coding-研究来源.md  设计依据 / 一手来源
```

## 防 oneshot 一句话

题面极简、需求开放；子目标/架构提示/评分点**沉到面试官文件、按需分级释放**。设计型靠开放度抗 AI，验证型靠极简需求 + 分级释放。详见 `Research/题1-oneshot实验.md`。
