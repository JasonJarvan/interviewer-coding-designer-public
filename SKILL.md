---
name: interviewer-coding-designer
description: Design and run an AI-Coding interview from a curated question bank. Use when the user wants to choose or generate a coding interview question, assess "how a candidate uses AI to code" (not algorithms), set up a take-home or a 30-minute design exercise, build a starter repo with hidden traps, produce an interviewer scorecard and a system-reference brief, drip-feed constraints to prevent AI one-shotting, run the live exercise, or score a coding/design round. Sister skill to interviewer-designer (which builds the resume-based interview manual); this one owns the coding-round question bank.
---

# Interviewer Coding Designer

Turns a curated AI-Coding question bank into a ready-to-run coding/design round. The focus is **how the candidate uses AI to build software** — task decomposition, feeding repo context, verifying generated code, reviewing diffs, catching hallucinations, knowing what NOT to delegate, keeping human ownership — not algorithm puzzles.

## Core Workflow

1. **Confirm interview time first — it decides the question type.** Before anything else, ask how the round is scheduled. Time maps directly to type:
   - **≥ 1–2h, take-home / async** → **Type 1** (`Index/Type1-index.md`): a runnable deliverable (system + README + tests + a note on how AI was used), graded against a reference solution. **Always do a live debrief afterward** (have them explain any one line / change a requirement on the spot) to defeat AI ghostwriting.
   - **~30 min, live, shared screen** → **Type 2** (`Index/Type2-index.md`): one vague-requirement → architecture-design exercise, no code required.
   - A small **review/verification-type** task (find/fix a bug in given code) can finish to smoke-test inside 30 min; an open **build/design-type** task only reaches an architecture-design doc in 30 min — set the deliverable accordingly (see `Templates/ai-coding-出题prompt.md` step 0).
   - Also confirm the **role dimension** (Agent / full-stack / platform / data) and the pass-bar vs bonus split, if not already given.

2. **Pick ONE question by role dimension — do not let the candidate choose.**
   - Type 2 core (one per dimension): Agent → 客服画像; full-stack → Next.js 流式; platform/bonus → 多租户隔离 (`Index/Type2-index.md`).
   - Type 1 by dimension: see `Index/Type1-index.md` (finalround / chatail / naive / mithra / nexad / 深至 …).
   - Need a variant? The **扩展池** (`QuestionPool/AI-Generated/扩展池/`) holds spares in the old detailed format. **Upgrade them on demand, not in bulk** — when one is selected, bring it to standard via step 3.

3. **Generate or upgrade a question to standard when needed.** Use `Templates/ai-coding-出题prompt.md` (fill in the candidate profile + the chosen seed) to have a doc-capable AI produce the full package: starter-repo spec, trap list, candidate-facing prompt, scorecard, live follow-ups, anti-cheat notes. Each Type 2 question must end up as three files (`Templates/Type2-标准.md`):
   - `README.md` — candidate-facing, **minimal**: one vague scenario + the task + the rule to clarify first. **No sub-goals, no architecture hints, no scoring criteria.**
   - `面试官-评分卡.md` — 题眼, common-wrong-answers, key architecture points, escalating follow-ups, strong/risk signals, **分级释放** (constraints to drip on request), **QA对** (candidate clarification questions → consistent interviewer answers), AI-workflow probe.
   - `面试官-系统全量信息.md` — a sourced reference brief (built via subagent; see "Subagent Usage").

4. **Anti-oneshot is the design discipline.** Keep the README minimal and the requirement open; push the "what should I do" decisions into the interviewer files and **release them only on request (分级释放)**. Design-type questions resist AI by openness/complexity; review-type questions resist by a minimal spec + tiered release. See `Research/题1-oneshot实验.md`.

5. **Run the exercise.**
   - Type 2 (30 min): ~8 min watch clarification/requirement-analysis (does the candidate ask the right questions before designing?) → ~18 min watch them use AI to produce an architecture design → ~4 min make them justify key decisions. Withhold the 题眼; only drip constraints from 分级释放 when asked; answer clarifications from the QA对 for口径 consistency.
   - Type 1: hand off the take-home; on return, run the mandatory debrief.

6. **Score against the question's `面试官-评分卡.md`.** Four dimensions (1–5): problem solving / design or code quality / verification (or design's verifiability) / communication, plus an AI-collaboration dimension. For design-type questions, **score requirement-analysis communication as a top-line item** (asks right questions, restates, draws boundaries). Apply the question's strong/risk signals and its hire/no-hire line. Use the live follow-ups (always include "explain this one line of your submission" and "I'm changing a requirement") to expose "one-shotted with AI but can't explain it".

## Subagent Usage

Use subagents for work that goes OUT to gather/produce evidence; reason over existing material yourself.

- **System-reference brief (`面试官-系统全量信息.md`)** — one subagent per question, researching the reference architecture, mature OSS/frameworks (with links), eval, production concerns, and a **candidate-common-omissions list** that doubles as follow-up ammunition. Required for every Type 2 question.
- **Generating / upgrading a question** — hand `Templates/ai-coding-出题prompt.md` (filled) to a doc-capable subagent to produce the full out-题 package; prefer one that can browse to verify dependencies/APIs really exist.
- **Do NOT use subagents** for picking a question, drip-release planning, or live scoring — those are reasoning over the bank you already have.

## Repository Map

```
interviewer-coding-designer/
├── SKILL.md                 — this file
├── Index/                   — navigation: pick a question from here
│   ├── README.md            — master index (start here)
│   ├── Type1-index.md       — take-home questions, by role dimension
│   ├── Type2-index.md       — 30-min design questions, by role dimension
│   └── 云平台选题卷.md       — platform-dimension variant menu
├── QuestionPool/            — the questions themselves
│   ├── AI-Generated/        — Type 2 (3 core compliant + 扩展池/ spares)
│   ├── RealCompany/         — Type 1 real-company take-homes + reference solutions
│   └── archive/             — retired questions (too simple / one-shottable); do not use
├── Templates/               — how to produce a question
│   ├── Type2-标准.md         — the Type 2 standard (three-file structure)
│   └── ai-coding-出题prompt.md — prompt to generate a full question package from a seed
└── Research/                — why this format works
    ├── 题1-oneshot实验.md    — the anti-one-shot experiment and the rules it produced
    └── ai-coding-研究来源.md  — design rationale / primary sources
```

## Output Rules

- Confirm interview time before designing — it determines the type and the deliverable.
- Pick the question for the candidate by role dimension; never offer a menu.
- Keep candidate-facing READMEs minimal; depth lives in interviewer files, released on request.
- Make the deliverable honest about the time box: design doc for open questions, fix+verify for review questions.
- Every Type 2 question needs all three files; cite sources in the system-reference brief.
- Never paste secrets (`.env`, API keys) or prior candidates' submissions into a question package.
- Score by stage actually reached, not by an idealized full cycle.
