# AI Coding 面试设计 · 研究来源（2024–2026）

题库与出题方法的依据，subagent 联网检索整理，主要为一手来源。

- **Anthropic 工程博客《Designing AI-resistant technical evaluations》** — https://www.anthropic.com/engineering/AI-resistant-technical-evaluations
  out-of-distribution 题、判断型工具投资、避免把题做到人都做不完。
- **Canva《Yes, You Can Use AI in Our Interviews. In fact, we insist》** — https://www.canva.dev/blog/engineering/yes-you-can-use-ai-in-our-interviews/
  2025-06 用「AI-Assisted Coding」替换 CS Fundamentals；五项能力、机场起降开放题、强/弱候选人画像。
- **interviewing.io《How to use AI in Meta's AI-assisted coding interview》** — https://interviewing.io/blog/how-to-use-ai-in-meta-s-ai-assisted-coding-interview-with-real-prompts-and-examples
  Meta 2025-10 试点；60min CoderPad 内置 AI；子任务原则、把 AI 当同事每行 review、「考的不是 prompt engineering」、40% AI 代码原样采用带安全漏洞。
- **Exponent《Google's AI-Assisted Coding Interview (2026 Guide)》** — https://www.tryexponent.com/blog/google-ai-coding-interview
  Code Comprehension 轮、模糊一句话题、AI fluency = prompt/validation/debug、「先问澄清还是先写代码」当首要观察点。
- **HackerRank《Designing AI-Integrated Coding Assessments That Mirror Real-World Work (2025)》** — https://www.hackerrank.com/writing/designing-ai-integrated-coding-assessments-real-world-work-2025-guide
  评分权重表（AI 协作约 20%）、多轮同仓库、强/弱信号。
- **HackerRank《Stopping AI Cheating in Remote Tech Assessments: 2025 Playbook》** — https://www.hackerrank.com/writing/stopping-ai-cheating-remote-tech-assessments-2025-playbook-recruiters
  多层验证、代码解释环节。
- **Fabric《How AI Cheating Killed Take-Home Assignments》** — https://fabrichq.ai/blogs/how-ai-cheating-killed-take-home-assignments
  作弊率 2025-06 的 15% → 12 月 35%；1.9 万次面试 38.5% 触发作弊信号；GPU overlay 躲屏幕共享检测；CoderPad 数据 68% 用 take-home、41% 用 hybrid；「解释不了第 7 行」。
- **DEV《Dear Vibe Coder: Your Code Is the Problem》** — https://dev.to/holasoymalva/dear-vibe-coder-your-app-works-your-code-is-the-problem-5fdc
  vibe coder 讲不清自己代码 vs AI-augmented engineer。
- **AI code review 幻觉特征**（假 API 签名、未用过的依赖、陌生栈过度依赖）— https://www.promptquorum.com/prompt-engineering/ai-code-review ， https://diffray.ai/blog/llm-hallucinations-code-review/

**注意/推断**：题 6 关于 Next.js 当前 streaming API 写法属基于框架演进的推断，出题前请用官方文档/Context7 核对；「哪些不该交给 AI」作为独立考点是综合各家「保持 ownership」表述的提炼，未见某家明文单列。部分公司做法经第三方（interviewing.io、Exponent）转述而非一手公告。
