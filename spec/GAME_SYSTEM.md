# REPLACED (末位淘汰) — Game System Design

## Overview

This document specifies the mechanical systems that govern gameplay balance, scoring, question generation, and outcome determination. The goal: **humans should win 45-55% of the time** across all games, with variance by role and difficulty.

## Question Generation System

### Block Structure

Every standard interview has 3 blocks and 7 questions:

| Block | Name | Weight | Questions | Question Types |
|-------|------|--------|-----------|----------------|
| 1 | 专业知识 (Domain Knowledge) | 40% | 3 | Knowledge Check, Technical Problem, Rapid Fire |
| 2 | 经验判断 (Experience & Judgment) | 35% | 2 | Experience Story, Scenario Judgment |
| 3 | 人类优势 (Human Edge) | 25% | 2 | Curveball, Boss's Trap |

Block weights affect the final score contribution (Block 1 scores are multiplied by 1.15, Block 2 by 1.0, Block 3 by 0.85). This means Block 1 contributes more raw points, but Block 3's question types have higher weight multipliers on Authenticity/Originality — the axes where humans excel. The net effect: **humans can win by dominating Blocks 2-3 even if they trail in Block 1**.

### Question Type Definitions

**Knowledge Check (知识检验)**
- What it tests: Domain expertise, factual recall, framework knowledge
- Prompt pattern: "请解释...", "什么是...", "如何理解..."
- Timer: 90s
- AI advantage: High. LLMs have broad, accurate knowledge.
- Human win condition: Demonstrate depth beyond textbook answers, connect to real-world nuance.

**Technical Problem (技术问题)**
- What it tests: Applied problem-solving, system design, analytical thinking
- Prompt pattern: "如何设计...", "请分析这个场景...", "给出你的方案..."
- Timer: 180s
- AI advantage: Moderate-high. LLMs produce structured, comprehensive solutions.
- Human win condition: Make practical tradeoffs, identify constraints the AI misses, propose unconventional solutions.

**Rapid Fire (快问快答)**
- What it tests: Breadth, composure under pressure, conciseness
- Prompt pattern: "请快速回答以下3个问题: 1)... 2)... 3)..."
- Timer: 60s total for all 3
- AI advantage: High (instant, parallel processing).
- Human win condition: Be concise and opinionated rather than comprehensive. Sharp answers beat thorough ones here.

**Experience Story (经验叙述)**
- What it tests: Real-world experience, self-awareness, storytelling
- Prompt pattern: "请分享一次...", "你遇到过...的情况吗？如何处理的？"
- Timer: 180s
- AI advantage: Low. AI must fabricate stories. Humans have real ones.
- Human win condition: Tell a specific, messy, real story with concrete details. Admit mistakes. Show growth.

**Scenario Judgment (情景判断)**
- What it tests: Decision-making in ambiguous situations, stakeholder management
- Prompt pattern: "假设你面对以下情况...", "你的老板要求你...但你认为..."
- Timer: 150s
- AI advantage: Low-moderate. AI gives balanced, hedge-everything answers. Humans can take a clear stand.
- Human win condition: Make a decisive choice and defend it. Don't hedge.

**Curveball (意外提问)**
- What it tests: Creativity, lateral thinking, personality
- Prompt pattern: "如果你只能...", "用一个比喻来形容...", "这个行业最大的谎言是什么？"
- Timer: 120s
- AI advantage: Low. AI gives predictable, "safe" creative answers.
- Human win condition: Be genuinely surprising. Say something the AI wouldn't say.

**Boss's Trap (陷阱题)**
- What it tests: Critical thinking, ability to push back, detecting flawed premises
- Prompt pattern: A deliberately vague, contradictory, or impossible brief. "我们需要在2周内同时提高质量、降低成本、加速上线..." or "这个需求文档有什么问题？"（the doc is intentionally flawed）
- Timer: 120s
- AI advantage: Very low. AI will try to satisfy the impossible constraints. Smart humans push back.
- Human win condition: **Don't answer the question as asked.** Instead: identify the contradiction, ask clarifying questions, or respectfully push back. The Evaluator heavily rewards this behavior.

### Question Generation Prompt Template

The Boss agent receives:
```
生成一个{question_type}类型的面试问题。
岗位: {role}
公司类型: {company_type}
候选人级别: {experience_level}
已问过的问题方向: {previous_question_topics}

要求:
- 问题必须与{role}岗位直接相关
- 难度适配{experience_level}级别
- 不要重复已问过的方向
- 问题长度: 1-3句话
- {question_type_specific_instructions}
```

Type-specific instructions:
- Knowledge Check: "直接提问一个专业知识点，不需要情景包装"
- Technical Problem: "描述一个具体的业务场景，要求候选人给出解决方案"
- Rapid Fire: "提出3个简短的子问题，每个需要1-2句话的回答"
- Experience Story: "用'请分享'或'你遇到过'开头，要求候选人讲述真实经历"
- Scenario Judgment: "描述一个有利益冲突或模糊性的职场情景，要求候选人做出选择"
- Curveball: "提一个出人意料的、需要创造性思维的问题，可以天马行空"
- Boss's Trap: "故意设置一个有矛盾或不合理之处的需求/任务，看候选人是否能识别问题"

## Scoring System

### The 5 Evaluation Axes

| Axis | What It Measures | Range | Typical Human | Typical AI |
|------|-----------------|-------|---------------|------------|
| Relevance (相关性) | Answers the actual question asked | 0-20 | 12-18 (variable) | 16-19 (consistent) |
| Depth (深度) | Analytical depth, professional substance | 0-20 | 10-18 (variable) | 15-18 (consistent) |
| Originality (原创性) | Novel insight, unexpected angle, surprise | 0-20 | 8-19 (high variance) | 8-13 (low variance) |
| Authenticity (真实性) | Feels like real experience, specific, vulnerable | 0-20 | 10-20 (high variance) | 6-14 (ceiling) |
| Communication (表达力) | Clear, concise, persuasive, appropriate tone | 0-20 | 10-17 | 14-17 |

Key insight: **AI has higher floors but lower ceilings on Originality and Authenticity.** Humans have lower floors but much higher ceilings. This means a good human answer can outscore AI significantly, but a bad human answer will lose to AI's consistent competence.

### Weight Multipliers by Question Type

| Question Type | Relevance | Depth | Originality | Authenticity | Communication |
|--------------|-----------|-------|-------------|--------------|---------------|
| Knowledge Check | ×2.0 | ×2.0 | ×0.5 | ×0.5 | ×1.0 |
| Technical Problem | ×1.5 | ×2.0 | ×1.0 | ×0.5 | ×1.0 |
| Rapid Fire | ×1.0 | ×0.5 | ×1.0 | ×0.5 | ×2.0 |
| Experience Story | ×1.0 | ×1.0 | ×1.0 | ×2.0 | ×1.0 |
| Scenario Judgment | ×1.0 | ×1.0 | ×1.5 | ×1.5 | ×1.0 |
| Curveball | ×0.5 | ×0.5 | ×2.0 | ×1.5 | ×1.0 |
| Boss's Trap | ×1.0 | ×0.5 | ×1.5 | ×2.0 | ×1.0 |

### Score Calculation

Per question:
```
weighted_score = (relevance × w_r) + (depth × w_d) + (originality × w_o) + 
                 (authenticity × w_a) + (communication × w_c)
```

Where `w_r, w_d, w_o, w_a, w_c` are the weight multipliers for that question type.

Per block:
```
block_score = sum(weighted_scores of questions in block) × block_multiplier
```

Block multipliers: Block 1 = 1.15, Block 2 = 1.0, Block 3 = 0.85.

Final score:
```
final_score = block_1_score + block_2_score + block_3_score
```

### Score Range & Calibration

With 7 questions and weighted scoring, the typical final score range is approximately 300-550 points. To display a clean number on the result card, normalize to 0-100:

```
display_score = round((raw_score - 250) / 3.5)  // maps ~250-600 to ~0-100
// Clamped to 0-100
```

Target distribution:
- AI score: typically 55-75 (out of 100)
- Human score: typically 35-80 (out of 100) — wider variance
- Average gap: ≤10 points
- Human win rate target: 45-55%

### Sudden Death Trigger

If `|human_final - ai_final| ≤ 5` (on the 0-100 scale), trigger sudden death:
- One additional question, type randomly selected from: Scenario Judgment, Curveball, or Boss's Trap (all human-favoring types — this is intentional, to give the human a fighting chance in the tiebreaker).
- Scored normally. Added to both totals.
- No second sudden death — after this, whoever leads wins. If still tied (extremely rare), human wins (the "benefit of the doubt" rule — thematically, in a tie, the human gets to keep their job).

## AI Competitor Calibration

### Difficulty Tiers

**初级 AI (Junior) — Target: Human wins 65% of the time**
- Answers are correct but generic
- Uses common frameworks without adapting them
- Examples are vague ("比如某公司曾经...")
- Never asks clarifying questions or pushes back
- Answer length: 100-200 characters (tends toward shorter)
- Prompt instruction: "回答正确但平庸，像一个刚毕业的学生按教科书答题"

**资深 AI (Senior) — Target: Human wins 45% of the time**
- Answers are comprehensive and well-structured
- Gives specific (but fabricated) examples that sound plausible
- Strong on frameworks, weak on genuine insight
- Never admits uncertainty or shows personality
- Answer length: 200-350 characters
- Prompt instruction: "回答全面且专业，但有明显的'AI味'——太均衡、太完美、太没有个人风格"

**超级 AI (Superintelligent) — Target: Human wins 30% of the time**
- Answers are genuinely impressive
- Shows novel thinking and connects unexpected dots
- Still can't: tell real stories, show genuine emotion, productively push back on bad premises
- Answer length: 250-400 characters
- Prompt instruction: "尽全力给出最好的回答，展现深度思考和创新视角。但不要假装有个人经历。"

### Answer Length Control

Critical: The AI competitor's answers should be roughly comparable in length to what a human would type in the given time. If the AI writes 500 characters for a 90-second question, it feels unfair (a human can type maybe 150-250 characters in 90 seconds). Use these target ranges:

| Timer | Human Typing Range | AI Target Range |
|-------|-------------------|-----------------|
| 60s | 50-150 chars | 80-180 chars |
| 90s | 100-250 chars | 120-280 chars |
| 120s | 150-350 chars | 180-350 chars |
| 150s | 200-400 chars | 220-400 chars |
| 180s | 250-500 chars | 250-450 chars |

## Outcome Determination

### Verdict Logic

```python
human_score = calculate_final_score(human_answers)
ai_score = calculate_final_score(ai_answers)
gap = human_score - ai_score

if abs(gap) <= 5:
    # Sudden death
    run_sudden_death_round()
    # Recalculate
    human_score = calculate_final_score(human_answers)  # including sudden death
    ai_score = calculate_final_score(ai_answers)
    gap = human_score - ai_score
    if gap >= 0:
        verdict = "HIRED"  # Tie goes to human
    else:
        verdict = "REPLACED"
elif gap > 0:
    verdict = "HIRED"
else:
    verdict = "REPLACED"
```

### Verdict Severity Scale

The gap size affects the verdict tone:

| Gap | Verdict Tone | Boss Reaction Style |
|-----|-------------|-------------------|
| Human wins by >15 | Decisive win | 强子 shows rare respect: "不错，你让我意外了。" |
| Human wins by 6-15 | Close win | 强子 is measured: "今天你比AI多了一点东西。" |
| Human wins by 0-5 | Barely survived | 强子 warns: "勉强过关。下次可能就没这么幸运了。" |
| AI wins by 1-5 | Narrow loss | 强子 is honest: "很接近，但AI在细节上赢了你。" |
| AI wins by 6-15 | Clear loss | 强子 is direct: "AI回答得更好。你需要提升的点很明确。" |
| AI wins by >15 | Decisive loss ("Roast" territory) | 强子 delivers a zinger. [MVP: generate roast one-liner] |

### Roast One-Liner Examples (for losses >15 points, MVP)

Pre-written pool (AI-generated per session in future):
- "AI用30秒写完了你3分钟的回答。而且更好。"
- "你的回答和AI的差距，大概就是PPT和Excel的差距。"
- "建议你去面试AI还没学会的岗位。比如...我想想...嗯..."
- "你输了，但别灰心。至少你打字速度还行。"
- "如果这是真正的面试，你现在应该在更新简历了。"

## Balance Levers

If playtesting reveals the human win rate is off-target, these are the tuning knobs:

**To increase human win rate:**
1. Increase Authenticity and Originality weight multipliers
2. Lower AI competitor's answer quality (adjust difficulty calibration prompt)
3. Add more Block 3 (Human Edge) questions
4. Make Boss's Trap questions more obviously flawed (easier for humans to catch)

**To decrease human win rate:**
1. Increase Relevance and Depth weight multipliers
2. Improve AI competitor's calibration (let it be more nuanced)
3. Add more Block 1 (Domain Knowledge) questions
4. Shorten timers (humans make more mistakes under pressure)

**To reduce variance (more consistent outcomes):**
1. Add more questions (9 instead of 7)
2. Narrow the Evaluator's scoring range (e.g., 10-18 instead of 8-18)
3. Reduce weight multiplier extremes

**To increase drama (more close games):**
1. Widen the sudden-death trigger (≤8 instead of ≤5)
2. Keep variance high on human scores
3. Make Block 3 worth more
