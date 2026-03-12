# REPLACED (末位淘汰) — Playable Prototype PRD

## Overview

- **Vision**: A game where you compete against an AI for your own job in a simulated interview — and find out if you'd be replaced.
- **Problem**: Everyone fears AI taking their job, but no one has a way to actually test it against themselves. This turns abstract anxiety into a concrete, personal, shareable experience.
- **Target Users**: Chinese professionals aged 25-40, tech-savvy, active on 即刻/小红书/微信, already anxious or curious about AI's impact on their career.
- **Success Metrics (Prototype)**:
  - A single player can complete a full interview loop in under 20 minutes
  - 5 test players report the experience as "tense" or "fun" (qualitative)
  - The result card makes at least 3/5 testers want to screenshot and share it
  - Core gameplay loop feels fair — losses sting but don't feel rigged

## User Stories

### Must-Have (P0)
- As a player, I want to **input my job role** so the interview is personalized to my actual work
- As a player, I want to **choose an AI opponent** so I feel like I'm competing against a specific rival
- As a player, I want to **answer interview questions under time pressure** so the experience feels like a real interview
- As a player, I want to **see the AI's answer side-by-side with mine** after each question so I can compare in real time
- As a player, I want to **receive a final verdict (HIRED or REPLACED)** with reasoning so the outcome feels meaningful
- As a player, I want to **see a shareable result card** so I can screenshot/save and share it

### Should-Have (P1)
- As a player, I want to **see the interviewer (强子) react** to each answer so the interview feels alive
- As a player, I want to **choose a company archetype** that changes the interview style
- As a player, I want a **sudden-death round when scores are close** so ties feel dramatic

### Nice-to-Have (P2)
- As a player, I want to **see my per-question score breakdown** after the game so I learn where I won/lost
- As a player, I want to **replay with different opponents** to compare results

## Core Features

### F1: Role Input & Interview Generation
- **Description**: Player inputs their job title (free text with autocomplete suggestions). The system generates a tailored interview based on this role.
- **User Value**: Makes the game deeply personal — "this is about MY job"
- **Acceptance Criteria**:
  - Free text input accepts any job title
  - System generates 7 role-relevant questions across 3 blocks
  - Questions feel specific to the stated role, not generic

### F2: AI Opponent Selection
- **Description**: Player picks from 2-3 AI "candidates" presented with personality profiles and a model name.
- **User Value**: Creates competitive framing and strategic choice
- **Acceptance Criteria**:
  - At least 2 opponent options displayed with name + description
  - Selected opponent's "personality" affects answer style (e.g., verbose vs concise)
  - Opponent choice is shown on the final result card

### F3: The Interview Loop (Core Gameplay)
- **Description**: 7 questions across 3 blocks. Each question: boss asks → timer starts → player types → submits → AI answer revealed side-by-side → boss micro-reaction → next question.
- **User Value**: The core tension and gameplay experience
- **Acceptance Criteria**:
  - Questions appear one at a time with visible countdown timer
  - Player can submit early or auto-submit on timeout
  - AI competitor's answer appears after player submits (not before)
  - Boss delivers a 1-line micro-reaction per question (no score revealed)
  - Transition text between blocks

### F4: Verdict & Result Card
- **Description**: After all questions, a deliberation animation plays, then the verdict is revealed with the boss's reasoning. A shareable result card image is generated.
- **User Value**: The payoff — emotional climax + shareable artifact
- **Acceptance Criteria**:
  - Deliberation pause of 3-5 seconds before verdict
  - Verdict shows HIRED (green) or REPLACED (red) with 2-3 sentence reasoning
  - Result card displays: role, company, opponent, scores, verdict, boss quote
  - Result card is downloadable as an image (PNG)
  - Result card includes a QR code or link back to the game

### F5: 强子 (Qiangzi) as Interviewer
- **Description**: The interviewer is the 强子 Tibetan fox character — deadpan, slightly sarcastic, professional. The character appears as an avatar throughout the interview and delivers all questions and reactions in character.
- **User Value**: Brand recognition + personality makes the interview memorable vs a generic chatbot
- **Acceptance Criteria**:
  - 强子 avatar visible during all interview phases
  - All boss dialogue is written in 强子's voice (cold humor, direct, slightly judgy)
  - Character tone is consistent across questions and verdict

## Scope & Constraints

### In Scope (Prototype)
- Single-page H5 web app, mobile-first
- 1 company archetype (tech company), 1 interviewer (强子)
- 2 AI opponents (e.g., "Claude" and "GPT")
- 7-question interview with 3 blocks
- Timer-based answer submission
- Side-by-side answer reveal
- 5-axis scoring evaluation (hidden during play)
- Final verdict with reasoning
- Static result card (styled div, screenshot-able)
- No authentication, no persistence, no backend database

### Out of Scope (Prototype)
- User accounts / login
- Multiple company archetypes (MVP)
- Persistent career profiles / history
- Server-side result card image generation (MVP)
- Energy/cooldown system (MVP)
- Leaderboards
- Any payment or virtual currency
- App store distribution
- WeChat mini-program
- Multiplayer or shared sessions
- Anti-cheat detection

### Constraints
- **Solo developer** — all code by one person using Claude Code
- **No company entity** — cannot accept payments, publish to app stores, or use WeChat Pay
- **Budget**: API costs only — Anthropic API for the 3 agents. Target <¥0.5 per game session.
- **Timeline**: 2-3 weeks to playable prototype
- **Hosting**: Vercel/Cloudflare free tier, no ICP needed
- **Tech stack**: React/Next.js + Anthropic API. No database for prototype (stateless sessions).

## Open Questions

- **[DECISION NEEDED]** Should the AI competitor's answer generation be streamed (word-by-word reveal) or pre-generated and shown with a typing animation? Streaming is more dramatic but adds latency. 
- **[DECISION NEEDED]** What is the exact "Both Passed" threshold? Current proposal: score gap ≤ 5 points triggers sudden death. Needs playtesting.
- **[DECISION NEEDED]** Should the player see numerical scores at all, or only the verdict + qualitative breakdown? Numbers feel gamey; qualitative feels more interview-like.
- **[TBD]** Exact autocomplete list for job role input — start with top 30 common Chinese professional roles, plus free text fallback.
