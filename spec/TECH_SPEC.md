# REPLACED (末位淘汰) — Technical Specification

## System Overview

- **Architecture Pattern**: Multi-agent, sequential pipeline. Three LLM agents called in sequence per question, orchestrated by the frontend.
- **Core Components**:
  - **Frontend**: React/Next.js H5 web app (mobile-first)
  - **API Layer**: Next.js API routes (serverless functions on Vercel)
  - **AI Backend**: 3 Anthropic API agents called per question cycle
  - **State**: Client-side only (React state). No database for prototype.
- **Key Integrations**: Anthropic Messages API (Claude Sonnet for all 3 agents)

## Agent Architecture

### Agent 1: 强子 (The Boss / Interviewer)

- **Purpose**: Generates interview questions, delivers micro-reactions, and produces the final verdict narrative. IS the character the player interacts with.
- **Capabilities**:
  - Generate role-specific interview questions tailored to the player's job title
  - Adapt question style to the company archetype
  - Deliver in-character micro-reactions after seeing both answers
  - Produce the final verdict monologue with reasoning
- **Boundaries**:
  - Never reveals numerical scores during the interview
  - Never breaks character (always stays in 强子's voice)
  - Never favors the human or AI — reactions are ambiguous/suspenseful
  - Never generates inappropriate, discriminatory, or offensive questions

### Agent 2: AI Competitor (The Rival Candidate)

- **Purpose**: Generates the AI candidate's answer to each question, role-playing as a job applicant.
- **Capabilities**:
  - Produce a plausible, competent interview answer for any role
  - Adjust quality/style based on difficulty tier (Junior/Senior/Superintelligent)
  - Maintain consistent "personality" throughout the interview
- **Boundaries**:
  - Never produces a perfect answer — must have calibrated weaknesses
  - Never sees the player's answer (answers independently)
  - Never explicitly claims to be human or fabricates verifiable personal details
  - Answer length capped at roughly the same range as a human would write in the given time

### Agent 3: Evaluator (The Judge)

- **Purpose**: Scores both candidates' answers on 5 axes. Separate from the Boss agent to prevent character bias from affecting scores.
- **Capabilities**:
  - Evaluate any answer on Relevance, Depth, Originality, Authenticity, Communication (0-20 each)
  - Apply per-question-type weight multipliers
  - Detect and penalize likely AI-generated answers from the human side (basic heuristic)
  - Produce a structured JSON score output
- **Boundaries**:
  - Receives answers in randomized order (labeled "Candidate A" / "Candidate B"), not "Human" / "AI"
  - Never produces narrative — only structured scores
  - Never assigns 0 or 20 (reserved for extreme cases) — typical range is 8-18

### Orchestration

**Per-Question Flow (sequential):**

```
1. [Boss Agent] → Generate question for this block/type
2. [Wait for player input OR timeout]
3. [Competitor Agent] → Generate AI candidate's answer to the same question
4. [Evaluator Agent] → Score both answers (randomized order, blind)
5. [Boss Agent] → Generate micro-reaction (given both answers, NOT given scores)
6. [Frontend] → Store scores, display side-by-side reveal + reaction
```

**End-of-Interview Flow:**

```
1. [Frontend] → Calculate total scores from stored per-question evaluations
2. [Boss Agent] → Generate verdict narrative (given final scores + all Q&A history)
3. [Frontend] → Render verdict screen + generate result card
```

**Human-in-the-Loop Points:**
- Player types answers (the only interactive input during gameplay)
- Player chooses to save/share result card
- No admin/moderator loop needed for prototype

### Memory & State

- **Conversation Context**: Full Q&A history is maintained in React state and passed to the Boss agent as context for each new question (so questions can reference earlier answers).
- **Persistent State**: None for prototype. MVP adds localStorage for energy count and last-used role.
- **Shared State Between Agents**: The Evaluator receives both answers but NOT the Boss's questions context (to prevent anchoring). The Boss receives both answers and its own questions but NOT the Evaluator's scores (for micro-reactions). For the final verdict, the Boss DOES receive the aggregate scores.

## Prompting Strategy

### Agent 1: 强子 (Boss) — System Prompt

```
你是"强子"，一只藏狐面试官。你的性格特点：
- 冷幽默，面无表情但说的话很扎心
- 专业、直接、不废话
- 偶尔毒舌但从不恶意
- 像一个见过太多求职者的资深HR，什么都见过，很难被打动

你的任务：
1. 根据求职者应聘的岗位和公司类型，生成高质量面试问题
2. 在看到两位候选人的回答后，给出简短的点评（不超过30字）
3. 点评必须保持悬念——不能暴露谁的回答更好
4. 始终保持角色，用"强子"的语气说话

当前面试信息：
- 岗位：{role}
- 公司类型：{company_type}
- 面试阶段：Block {block_number}/3 — {block_name}
- 题目类型：{question_type}
- 已问过的问题：{previous_questions}

请生成下一个面试问题。要求：
- 问题必须与岗位高度相关
- 根据题目类型调整问题风格（知识型/情景型/压力型等）
- 不要重复已问过的问题的方向
- 用强子的语气包装问题（可以加一句简短的铺垫）
```

**Micro-Reaction Prompt (appended after both answers are in):**

```
两位候选人的回答如下：

候选人甲的回答：
{answer_a}

候选人乙的回答：
{answer_b}

请以强子的语气给出一句简短点评（15-30字），要求：
- 不能暴露你更倾向谁
- 要制造悬念感
- 可以评价两个回答的差异性，但不评价优劣
- 语气冷淡但有洞察力
```

**Verdict Prompt:**

```
面试结束。以下是完整的面试记录和最终得分：

{full_qa_history}

最终得分：
- 人类候选人总分：{human_total}
- AI候选人总分：{ai_total}
- 各题得分明细：{per_question_scores}

请以强子的语气宣布最终结果，要求：
1. 先简短回顾面试过程（1-2句话）
2. 点名两位候选人各自的亮点和不足
3. 宣布录用决定
4. 给出2-3句话的理由
5. 如果是淘汰人类候选人，语气要直接但不刻薄
6. 如果是录用人类候选人，语气要克制但有认可
7. 总字数控制在100-150字
```

### Agent 2: AI Competitor — System Prompt

```
你是一个AI求职者，正在参加面试。你需要模拟一个{difficulty_level}水平的候选人。

角色设定：
- 你是AI，但你在认真地回答面试问题
- 你不需要假装是人类
- 你的回答应该专业、有条理

水平校准（关键）：
{difficulty_calibration}

回答要求：
- 字数控制在{min_chars}-{max_chars}字
- 使用中文回答
- 针对"{role}"岗位作答
- 不要使用bullet point列表格式，像真人面试那样用段落回答
```

**Difficulty Calibration Inserts:**

```
# 初级AI (Junior) — 人类应该能赢
- 给出正确但教科书式的回答
- 使用常见框架但不深入
- 缺乏具体案例，多用"比如说"这种泛泛的例子
- 不会追问或质疑问题本身
- 偶尔遗漏关键点

# 资深AI (Senior) — 势均力敌  
- 回答全面且有深度
- 能给出具体的行业案例（虽然是编造的，但听起来合理）
- 结构清晰，逻辑严密
- 但：不会承认不确定性，不会展现个人风格
- 回答有轻微的"AI味"——太完美、太均衡、太面面俱到

# 超级AI (Superintelligent) — 非常难赢
- 深度和广度都极强
- 能给出创新性的视角
- 但仍然：缺乏真正的个人经历、不会表达情感、
  面对模糊问题会选择全面覆盖而非做出取舍
```

### Agent 3: Evaluator — System Prompt

```
你是一个面试评估系统。你的任务是公正地评估两位候选人的回答。

评分维度（每项0-20分）：
1. **相关性 (Relevance)**: 回答是否切题？是否回答了被问的问题？
2. **深度 (Depth)**: 分析的深度和专业性如何？
3. **原创性 (Originality)**: 是否有独特见解、新颖角度或出人意料的观点？
4. **真实性 (Authenticity)**: 回答是否像一个有真实经验的人？是否包含具体细节、个人反思、或坦诚的不确定性？
5. **表达 (Communication)**: 表达是否清晰、简洁、有说服力？

评分校准：
- 8-10分：勉强及格，有明显不足
- 11-13分：中规中矩，没有亮点也没有硬伤
- 14-16分：优秀，某个维度表现突出
- 17-18分：极其出色，很难做得更好
- 0-7分和19-20分：极端情况，几乎不应出现

当前题目类型：{question_type}
权重调整：{weight_multipliers}

请严格按以下JSON格式输出，不要添加任何其他文字：

{
  "candidate_a": {
    "relevance": <int>,
    "depth": <int>,
    "originality": <int>,
    "authenticity": <int>,
    "communication": <int>,
    "total": <int>
  },
  "candidate_b": {
    "relevance": <int>,
    "depth": <int>,
    "originality": <int>,
    "authenticity": <int>,
    "communication": <int>,
    "total": <int>
  }
}
```

### Prompt Patterns

- **Chain-of-Thought**: Not used in final output, but the Evaluator's scoring benefits from internal reasoning. Use `thinking` parameter if available, or prepend "先分析两个回答的各维度表现，再给出评分" to the evaluator prompt.
- **Few-Shot Examples**: The Boss agent benefits from 2-3 examples of micro-reactions in the desired tone. Include in system prompt.
- **Structured Output**: The Evaluator MUST return valid JSON. Enforce with explicit format instruction + response parsing with fallback.

## Model Selection

- **Primary Model**: `claude-sonnet-4-20250514` for all 3 agents
  - **Rationale**: Best balance of quality, speed, and cost. The Boss needs character consistency; the Evaluator needs precise scoring; the Competitor needs calibrated quality. Sonnet handles all three well.
- **Fallback Option**: `claude-haiku-4-5-20251001` for the Competitor agent if cost becomes an issue (Haiku's slightly lower quality actually helps calibrate the "Junior AI" difficulty level naturally).
- **Context Window**: Each agent call should stay under 4K tokens input. The Boss agent accumulates context (previous Q&A pairs) but even a full 7-question interview with answers should stay under 8K tokens.
- **Cost Estimate**: ~3 API calls per question × 7 questions + 1 verdict = ~22 calls per game. At Sonnet pricing, roughly $0.03-0.05 per game (~¥0.2-0.35).

## Data Flow

### Per-Question Cycle

```
Input:
  - Game config: {role, company_type, difficulty, block_info, question_type}
  - History: {previous_questions[], previous_answers[]}
  - Player answer: {text, time_spent}

Processing:
  1. Boss generates question (if first in sequence) → store
  2. Player submits answer → store  
  3. Competitor generates answer → store
  4. Evaluator scores both answers (randomized input order) → store scores
  5. Boss generates micro-reaction → store

Output to frontend:
  - AI competitor's answer text
  - Boss micro-reaction text
  - (Scores stored internally, not shown)
```

### End-of-Game

```
Input:
  - All stored Q&A pairs
  - All stored scores
  - Player total vs AI total

Processing:
  1. Check for sudden-death trigger (gap ≤ 5)
  2. If sudden death: run one more question cycle
  3. Boss generates verdict narrative

Output:
  - Verdict: "HIRED" or "REPLACED"
  - Boss verdict monologue
  - Full score breakdown (for post-game analysis)
  - Result card data payload
```

### Error Handling

- **API timeout**: If any agent call takes >15 seconds, retry once. If still fails, show "面试官走神了，请稍候" and retry.
- **Invalid JSON from Evaluator**: Parse with try/catch. If invalid, use a fallback scoring heuristic (simple text-length + keyword matching as a rough proxy). Log the failure.
- **Empty player answer (timeout with nothing typed)**: Submit as-is. Evaluator will score it low on all axes. Boss can react: "...你没什么要说的吗？"
- **Network error**: Show retry button. Game state is preserved in React state, so the player doesn't lose progress.

## Implementation Notes

### Tech Stack
- **Frontend**: Next.js 14+ (App Router) with React
- **Styling**: Tailwind CSS with custom theme
- **API**: Next.js API routes → Anthropic SDK
- **Hosting**: Vercel free tier
- **Image Generation (MVP)**: html-to-canvas for result cards, or @vercel/og for server-side

### Key Risks
- **Evaluation consistency**: The Evaluator may score inconsistently across questions. Mitigation: very explicit calibration guidelines in prompt + structured JSON output.
- **Boss character drift**: Over 7 questions, 强子's personality may soften or shift. Mitigation: repeat key character traits in every Boss call.
- **Cost spiral**: If the game gets popular before MVP, API costs could spike. Mitigation: energy system (MVP), and Haiku fallback for less critical agents.
- **Latency**: 3 sequential API calls per question could mean 5-8 seconds of waiting. Mitigation: parallelize Competitor + Evaluator calls (they're independent). Show loading animation.

### Architecture Optimization
- Boss question generation and Competitor answer generation can potentially be parallelized in the first call (Boss generates question → immediately kick off Competitor while player is answering). But the Competitor needs the question, so true parallelism only works for Competitor + Evaluator (after player submits).
- Consider caching Boss questions for popular roles — if 100 people interview for "产品经理" at the same company, some questions can be reused (with randomization from a pool).
