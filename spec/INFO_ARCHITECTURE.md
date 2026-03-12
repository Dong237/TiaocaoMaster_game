# REPLACED (末位淘汰) — Information Architecture

## Site Map

```
Landing Page (/)
├── Setup Flow (inline, not separate pages — single scrollable flow)
│   ├── Step 1: Role Input
│   ├── Step 2: Experience Level
│   ├── Step 3: Company Selection
│   └── Step 4: Opponent Selection
├── Interview Room (/interview — or same page, state-driven)
│   ├── Question View (repeats 7x)
│   │   ├── Question Display
│   │   ├── Answer Input + Timer
│   │   ├── Side-by-Side Reveal
│   │   └── Boss Reaction
│   └── Block Transitions (between blocks)
├── Verdict Screen
│   ├── Deliberation Animation
│   ├── Verdict Reveal
│   └── Boss Monologue
├── Result Screen
│   ├── Result Card (shareable)
│   ├── Score Breakdown [P2]
│   └── Actions (Save / Play Again)
└── [FUTURE] Profile / History
```

## Navigation Model

- **Primary Nav**: There is no traditional nav bar. The game is a **linear flow** — the player progresses through screens in sequence. There is no back button during the interview (you can't go back to re-answer a question). The only global navigation is:
  - Logo/title (top left) — clicking it during setup returns to landing. During interview, it does nothing (no escape mid-interview).
  - "再来一局" (Play Again) on the result screen — returns to Setup.

- **Secondary Nav**: None for prototype. MVP adds a small "剩余次数: X/3" indicator in the header.

- **User Flow**: Strictly linear. Landing → Setup → Interview → Verdict → Result. No branching except the "Both Passed" sudden-death fork.

## Content Structure

### Screen 1: Landing Page

- **Purpose**: Hook the player. Create urgency. Get them to start.
- **Key Elements**:
  - 强子 avatar (centered, hero size)
  - Headline: "你的岗位，AI也在面试。" (large, bold)
  - Sub-headline: "和AI竞聘同一个职位，看谁能留下来。"
  - Social proof stat: "今日已有 X 人参加面试" [MVP, placeholder for prototype]
  - CTA button: "开始面试" (primary, large, centered)
  - Footer: "by 强子 · 一个让你直面AI的游戏" (small, muted)
- **Entry Points**: Direct URL, QR code from result card, social media link
- **Exit Points**: → Setup flow (via CTA button)

### Screen 2: Setup Flow

- **Purpose**: 4 quick choices to personalize the interview. Should feel fast, not like a form.
- **Key Elements**:
  - Step indicator (1/4, 2/4, etc. — subtle dots, not a progress bar)
  - Each step is a single choice presented as cards or large tap targets
  - **Step 1 - Role Input**: Text input with autocomplete dropdown. Placeholder: "你的岗位是？". Below: popular suggestions as tappable chips ("产品经理", "前端工程师", "设计师", ...)
  - **Step 2 - Experience**: 3 large cards (初级 / 中级 / 资深), each with a subtitle (e.g., "1-3年经验")
  - **Step 3 - Company**: Company cards showing name, vibe line, difficulty stars. Prototype: 1 card (auto-selected). MVP: 3-4 cards.
  - **Step 4 - Opponent**: AI rival cards showing avatar/icon, name ("Claude Sonnet"), personality line ("冷静、全面、偶尔啰嗦"), and difficulty/win rate [MVP]
  - After Step 4: a "准备好了" (Ready) button triggers the transition to Interview Room
- **Entry Points**: From landing page CTA
- **Exit Points**: → Interview Room (via Ready button), or → Landing (via back/logo during setup)

### Screen 3: Interview Room — Question View

- **Purpose**: The core gameplay. One question at a time, full attention.
- **Key Elements**:
  - **Top bar**: Block indicator ("专业知识 · 第1题/共3题"), timer bar (animated, full-width, shrinking)
  - **Boss section**: 强子 avatar (small, left-aligned) + question text (chat bubble style, right of avatar)
  - **Input section**: Multiline textarea, full width. Character count / guidance below. "提交" button (primary, bottom-right)
  - **Timer**: Visual progress bar at top, turns yellow at 30%, red at 10%. Numbers shown (remaining seconds)
- **After submit — Side-by-side reveal**:
  - Layout switches to two columns (or stacked on narrow mobile)
  - Left column: "你的回答" with player's text
  - Right column: "AI的回答" with competitor's text (typing animation reveal)
  - Below both: 强子 avatar + micro-reaction text (chat bubble)
  - "下一题 →" button at bottom
- **Entry Points**: From setup (first question) or from previous question's "下一题"
- **Exit Points**: → Next question, → Block transition, or → Verdict (after Q7)

### Screen 4: Block Transition

- **Purpose**: Brief breath between interview sections. Signals the shift in question type.
- **Key Elements**:
  - Full-screen overlay (semi-transparent)
  - Block name in large text: "第二部分：情景分析"
  - Brief subtitle: "接下来的问题会更考验你的判断力"
  - Auto-advances after 2-3 seconds (or tap to skip)
- **Entry Points**: After last question of a block
- **Exit Points**: → First question of next block (auto-advance)

### Screen 5: Verdict Screen

- **Purpose**: The emotional climax. Maximum dramatic tension.
- **Key Elements**:
  - **Deliberation phase**: 强子 avatar centered, "思考中..." animation (e.g., avatar with subtle animation, or dots). Lasts 3-5 seconds. Dark/muted background to build tension.
  - **Reveal**: Background shifts. Large text appears:
    - If HIRED: "录用" in green, with a subtle checkmark animation
    - If REPLACED: "淘汰" in red, with a stamp-down animation
  - **Both Passed fork**: If triggered, show "两位候选人都很优秀... 加试一轮。" Then transition to one more question (same Question View), then back to verdict.
  - **Boss monologue**: Below the verdict, 强子 avatar + verdict text (100-150 chars). Appears with a typing animation.
  - **CTA**: "查看完整结果 →" button at bottom
- **Entry Points**: From last question's completion
- **Exit Points**: → Result screen

### Screen 6: Result Screen

- **Purpose**: The deliverable. Save, share, or replay.
- **Key Elements**:
  - **Result Card** (the shareable artifact): Centered, card-shaped container with:
    - Game logo / 强子 avatar (small, top)
    - Role + Company
    - "YOU vs AI" with both names
    - Score comparison (e.g., "72 vs 68" or just verdict text)
    - Verdict badge ("HIRED ✓" or "REPLACED ✗")
    - 强子 quote (1 line from the verdict)
    - Game URL text (small, bottom)
  - **Action buttons** (below the card):
    - "保存图片" — saves card as PNG
    - "再来一局" — returns to Setup
    - [MVP] "挑战朋友" — generates a challenge link
  - **[P2] Score Breakdown** (expandable section below actions):
    - Per-question scores on 5 axes
    - Radar chart comparing human vs AI
    - "你的优势: 真实性、原创性" / "AI的优势: 深度、相关性" summary
- **Entry Points**: From verdict screen
- **Exit Points**: → Setup (Play Again), → External (save/share image), → Score Breakdown (expand)

## Data Display Patterns

- **Cards**: Used for selection (company, opponent) — each card is a tappable container with title, subtitle, and optional badge/icon. Excalidraw-style hand-drawn border.
- **Chat Bubbles**: Used for all 强子 dialogue — question text, micro-reactions, verdict. Left-aligned avatar + right-aligned bubble.
- **Side-by-Side Comparison**: Used for answer reveal — two columns (or stacked on mobile) with clear "你" and "AI" labels.
- **Timer Bar**: Full-width horizontal bar at top of question view. Animated shrink. Color transitions.
- **Result Card**: Fixed aspect ratio container (~3:4 portrait), designed to look good as a standalone screenshot. Clean borders, centered layout.
- **Forms**: Minimal — only the role text input and the answer textarea. No dropdowns, no checkboxes. Everything else is card-taps.
