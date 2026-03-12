# REPLACED (末位淘汰) — Functional Requirements

## Authentication & Authorization

- **Auth Method**: None for prototype. Fully anonymous, stateless sessions.
- **User Roles**: Single role — anonymous player.
- **Session Handling**: Game state lives in React state. Refreshing the page resets the game. No persistence.

## Core Functionality

### Setup Phase

- **[REQ-001]** `[P0]`: Player can input a job title via a text input field with autocomplete suggestions
- **[REQ-002]** `[P0]`: System provides at least 20 common role suggestions (产品经理, 前端工程师, UI设计师, 数据分析师, etc.) that filter as the player types
- **[REQ-003]** `[P0]`: Player can submit any free-text role, not limited to suggestions
- **[REQ-004]** `[P0]`: Player can select experience level from 3 options: 初级 (Junior), 中级 (Mid), 资深 (Senior)
- **[REQ-005]** `[P1]`: Player can select a company archetype (1 for prototype: tech company "字节跳动式")
- **[REQ-006]** `[P0]`: Player can select an AI opponent from 2 options, each displaying a name, personality description (1 line), and difficulty indicator
- **[REQ-007]** `[P0]`: After all selections, a "开始面试" button initiates the interview

### Interview Phase

- **[REQ-010]** `[P0]`: The system generates 7 questions distributed across 3 blocks:
  - Block 1 (专业知识): 3 questions (Knowledge Check, Technical Problem, Rapid Fire)
  - Block 2 (经验判断): 2 questions (Experience Story, Scenario Judgment)
  - Block 3 (人类优势): 2 questions (Curveball, Boss's Trap)
- **[REQ-011]** `[P0]`: Questions are generated one at a time by the Boss agent, not all pre-generated
- **[REQ-012]** `[P0]`: Each question displays with the 强子 avatar, question text, and a visible countdown timer
- **[REQ-013]** `[P0]`: Timer durations per question type:
  - Knowledge Check: 90 seconds
  - Technical Problem: 180 seconds
  - Rapid Fire: 60 seconds
  - Experience Story: 180 seconds
  - Scenario Judgment: 150 seconds
  - Curveball: 120 seconds
  - Boss's Trap: 120 seconds
- **[REQ-014]** `[P0]`: Player types their answer in a multiline text input
- **[REQ-015]** `[P1]`: Text input shows a soft character guidance (e.g., "建议 100-400 字") but does NOT enforce a hard limit
- **[REQ-016]** `[P0]`: Player can submit early via a "提交" button
- **[REQ-017]** `[P0]`: When timer reaches 0, whatever is typed is auto-submitted
- **[REQ-018]** `[P0]`: After player submits, the AI competitor's answer is generated and displayed alongside the player's answer in a side-by-side layout
- **[REQ-019]** `[P0]`: The AI answer appears with a brief delay (minimum 1.5 seconds) to simulate thinking, then reveals with a typing/fade animation
- **[REQ-020]** `[P0]`: After both answers are visible, 强子 delivers a micro-reaction (1 line, 15-30 characters)
- **[REQ-021]** `[P0]`: A "下一题" button (or auto-advance after 3 seconds) proceeds to the next question
- **[REQ-022]** `[P1]`: Between blocks, a transition screen shows the block name (e.g., "第二部分：情景分析") for 2 seconds
- **[REQ-023]** `[P0]`: All Q&A pairs are stored in React state and passed as context to subsequent Boss agent calls

### Evaluation Phase

- **[REQ-030]** `[P0]`: After each question, the Evaluator agent scores both answers on 5 axes (0-20 each)
- **[REQ-031]** `[P0]`: Answers are sent to the Evaluator in randomized order, labeled "Candidate A/B" (not "Human/AI")
- **[REQ-032]** `[P0]`: Per-question weight multipliers are applied based on question type:
  - Knowledge Check: Relevance ×2, Depth ×2
  - Technical Problem: Depth ×2, Relevance ×1.5
  - Rapid Fire: Communication ×2
  - Experience Story: Authenticity ×2
  - Scenario Judgment: Authenticity ×1.5, Originality ×1.5
  - Curveball: Originality ×2
  - Boss's Trap: Authenticity ×2, Originality ×1.5
- **[REQ-033]** `[P0]`: Weighted scores are summed across all questions for a final total per candidate
- **[REQ-034]** `[P0]`: Scores are NOT shown to the player during the interview

### Verdict Phase

- **[REQ-040]** `[P0]`: After all 7 questions, the system calculates final totals
- **[REQ-041]** `[P1]`: If score gap ≤ 5 points, trigger "Both Passed" sudden-death round (1 additional question)
- **[REQ-042]** `[P0]`: A deliberation animation plays for 3-5 seconds (强子 reviewing notes)
- **[REQ-043]** `[P0]`: Verdict is revealed: "录用" (HIRED) in green or "淘汰" (REPLACED) in red
- **[REQ-044]** `[P0]`: Boss delivers a verdict monologue (100-150 characters) explaining the decision
- **[REQ-045]** `[P0]`: Player can tap "查看结果卡片" to see the shareable result card

### Result Card

- **[REQ-050]** `[P0]`: Result card is a styled component displaying:
  - Game title / logo
  - Role name
  - Company name
  - AI opponent name and model
  - Player score vs AI score
  - Verdict text ("HIRED" or "REPLACED")
  - 强子's verdict quote (1 line)
  - A URL or text link to the game
- **[REQ-051]** `[P0]`: Result card is screenshot-friendly (clean white/dark background, no scrolling, fixed aspect ratio)
- **[REQ-052]** `[P1]`: A "保存图片" button triggers html-to-canvas to download the card as PNG
- **[REQ-053]** `[P2]`: Per-question score breakdown accessible via a "查看详情" expandable section

### Post-Game

- **[REQ-060]** `[P0]`: A "再来一局" button resets the game to the Setup Phase
- **[REQ-061]** `[P2]`: Previous role/opponent selection is pre-filled for convenience

## Input/Output Specifications

- **Job Role Input**: Free text, 2-20 Chinese characters. Empty input not allowed.
- **Experience Level**: Single select from 3 fixed options.
- **Company Selection**: Single select from available archetypes (1 for prototype).
- **Opponent Selection**: Single select from 2-3 options.
- **Interview Answers**: Free text, multiline. No hard character limit. Soft guidance: 100-400 characters.
- **Timer Input**: No input — auto-submits at 0.
- **Result Card Output**: Styled HTML div (prototype) or PNG image (MVP).

## Error Handling

- **Empty answer submission**: Allowed. Evaluator will score low. Boss may comment on the silence.
- **API call failure**: Show "面试官走神了..." with a retry button. Retry up to 2 times. After 2 failures, show "今天面试出了点技术问题，请稍后再试" with a reset button.
- **Slow API response (>10s)**: Show a loading indicator with flavor text (强子语录 rotating). Do not timeout — wait for the response.
- **Invalid Evaluator JSON**: Fallback to a simple heuristic: score = (answer_length_normalized × 10 + 10). Log the error for debugging.
- **Browser refresh mid-interview**: Game state is lost. Show landing page. No recovery for prototype.

## Performance Requirements

- **Initial Page Load**: < 2 seconds on 4G mobile
- **Question Generation (Boss)**: < 5 seconds from request to display
- **AI Answer Generation (Competitor)**: < 5 seconds
- **Evaluation**: < 3 seconds (can run in parallel with answer display)
- **Result Card Render**: < 1 second
- **Concurrent Users**: Prototype targets < 50 concurrent. Vercel free tier should handle this.

## Data Requirements

- **Storage**: None for prototype. All state in-memory (React state).
- **Privacy**: Player answers are sent to Anthropic API and not stored. No PII collected.
- **Retention**: Zero — nothing persists after the browser tab closes.
- **Analytics (Prototype)**: None required. Optional: Vercel Analytics for page views.
