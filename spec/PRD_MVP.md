# REPLACED (末位淘汰) — Viral-Ready MVP PRD

> This document describes the MVP as an upgrade from the Playable Prototype. All prototype features are inherited unless explicitly modified. Only new, changed, or upgraded features are listed.

## Overview

- **Vision**: Same as prototype — but now optimized for strangers to play, share, and bring other strangers in.
- **Problem Upgrade**: Prototype validates the core loop. MVP validates the viral loop — can a shared result card bring in new players who then share their own cards?
- **Target Users**: Same demographic, but now reached through social distribution rather than personal invitation.
- **Success Metrics (MVP)**:
  - 1,000 unique game completions within first 2 weeks of launch
  - ≥15% of players save/download their result card
  - ≥5% share-to-play conversion (someone sees a card → clicks link → completes a game)
  - Average session time: 12-20 minutes
  - Return rate: ≥20% of players play a second game within 7 days
  - Human win rate across all games: 40-60% (indicates healthy calibration)

## New User Stories (additions to Prototype)

### Must-Have (P0)
- As a player, I want to **choose from multiple company archetypes** so different interviews feel meaningfully different
- As a player, I want to **input a fully custom job role** and get a tailored interview, not just pick from a list
- As a player, I want a **polished, downloadable result card image** (not just a screenshot of a div) optimized for sharing on XHS/WeChat/即刻
- As a player, I want to **see a post-game analysis** breaking down which questions I won/lost and why

### Should-Have (P1)
- As a player, I want an **energy system** (3 free plays/day) so the experience feels scarce and valuable
- As a player, I want to **see aggregate stats** ("2,847 people interviewed for this role today. Human win rate: 43%") for social proof
- As a player, I want **smooth mobile UX** — touch-friendly, no horizontal scrolling, keyboard doesn't cover the input area
- As a returning player, I want the site to **remember my last role** (localStorage) so I don't re-enter it

### Nice-to-Have (P2)
- As a player, I want a **"Challenge a Friend" link** — send someone the same interview I just did so we can compare results
- As a player, I want to see **"Roast" cards** when I lose badly — a humorous one-liner from 强子 designed to be funny enough to share
- As a player, I want to **toggle language** (CN/EN) for the interface — questions remain in Chinese but UI labels can switch

## Upgraded Features (changes from Prototype)

### F1 Upgrade: Role Input → Role + Company Selection
- **What changes**: Instead of 1 company archetype, offer 3-4 company types. Each changes the interviewer style, question weighting, and block structure.
- **Company roster**:
  - 字节跳动式 (ByteNova) — strict, technical, fast-paced. Weights: Depth 2x, Relevance 1.5x.
  - 麦肯锡式 (McKinley) — case-study driven, structured thinking. Weights: Communication 2x, Depth 1.5x.
  - 创意热店 (Wildfire Creative) — open-ended, creative, vibe-driven. Weights: Originality 2x, Authenticity 1.5x.
  - 初创公司 (Stealth Startup) — ambiguous, generalist, founder-mindset. Weights: Authenticity 2x, Originality 1.5x.
- **Each company has**: a name, a 1-line vibe description, a difficulty indicator (1-5 stars), and a distinct question generation prompt.
- **强子 adapts per company**: same character, but the tone shifts — more curt at ByteNova, more philosophical at Startup, more playful at Creative.

### F2 Upgrade: AI Opponent → Opponent with Win Rate Display
- **What changes**: Opponents now show a dynamic win rate per role type (calculated from aggregate game data once >50 games exist for that role). Before 50 games, show "数据积累中" (Collecting data).
- **Why**: Win rates make the opponent choice strategic and make the result more shareable ("I beat the model with 67% win rate").

### F3 Upgrade: Interview Loop → Polished with Transitions & Animations
- **What changes**:
  - Typing animation on boss questions (not instant)
  - Smooth transition animations between blocks ("第二部分：情景分析" with a brief fade)
  - AI answer reveal: word-by-word fade-in (not all at once)
  - Timer bar is animated (shrinking progress bar, color shifts yellow→red in last 20%)
  - Mobile keyboard handling: input area scrolls into view, never hidden behind keyboard
- **Why**: Prototype can feel raw. MVP needs to feel like a finished product that strangers trust.

### F4 Upgrade: Result Card → Server-Side Generated Image
- **What changes**:
  - Result card generated as a real PNG image (not a styled div)
  - Optimized dimensions: 1080x1440 for XHS, 1080x1920 for WeChat Moments
  - Includes embedded QR code linking back to game with UTM tracking
  - Two card designs: "HIRED" (green, professional) and "REPLACED" (red, ominous stamp)
  - "Roast" variant for losses where score gap > 15 points — includes a 强子 one-liner zinger
  - Card includes: role, company, opponent model name, both scores, verdict, boss quote, game link
- **Why**: The result card IS the product. If it doesn't look good enough to share, nothing else matters.

### New Feature: F6 — Post-Game Analysis
- **Description**: After the verdict, players can tap "查看详细分析" to see a breakdown: per-question scores on each axis, which questions the human won vs AI won, a radar chart comparing the two candidates, and a 1-paragraph "replaceability analysis" for their role.
- **User Value**: Turns a 15-minute game into genuine self-knowledge. Gives people a reason to play multiple times with different roles.
- **Acceptance Criteria**:
  - Shows 5-axis score comparison per question
  - Visual radar chart (simple, canvas-based or chart lib)
  - 1-paragraph AI-generated analysis of the player's strengths/weaknesses vs AI
  - Accessible via a "查看详情" button on the result screen

### New Feature: F7 — Energy System
- **Description**: 3 free plays per day, resets at midnight (local time). Tracked via localStorage. No account required.
- **User Value**: Creates scarcity — each play feels valuable. Prevents API cost explosion.
- **Acceptance Criteria**:
  - Player sees "今日剩余面试次数: X/3" on landing page
  - When energy is 0, CTA changes to "明天再来" with countdown to midnight
  - Sharing a result (detected by clicking the share/download button) grants +1 bonus play
  - localStorage-based — yes, clearable, but that's acceptable at this stage

### New Feature: F8 — Aggregate Social Proof
- **Description**: Landing page and job selection screen show live-ish aggregate stats: total games played, human win rate per role, "trending roles" (most played this week).
- **User Value**: Social proof ("thousands of people are playing this") + curiosity driver ("PMs have a 48% win rate... can I do better?")
- **Acceptance Criteria**:
  - Stats update at least daily (can be a simple JSON file updated by a cron job)
  - Displayed on landing page and role selection screen
  - No personally identifiable data exposed

## Scope & Constraints (MVP-specific)

### In Scope (MVP, added to prototype)
- 3-4 company archetypes with distinct interviewer tones
- Custom role input (free text, any job)
- Server-side or canvas-based result card image generation
- Post-game analysis with radar chart
- Energy/cooldown system (localStorage)
- Aggregate stats display
- Mobile-optimized responsive design
- UTM-tracked QR codes on result cards
- Basic analytics (game completions, share clicks, referral sources)

### Out of Scope (MVP)
- User accounts / authentication (Phase 4)
- Persistent career profiles (Phase 4)
- Leaderboards (Phase 4)
- "Challenge a Friend" mode (Phase 5)
- Payment / subscription (Phase 6)
- Multiple languages
- Backend database beyond simple aggregate stats

### Constraints (same as prototype, plus)
- **API cost target**: <¥0.3 per game session (optimize prompts, use caching for common roles)
- **Timeline**: 3 additional weeks after prototype (weeks 4-6)
- **Performance**: First question must appear within 3 seconds of starting the interview
- **Image generation**: Result card must be generated within 2 seconds

## Open Questions

- **[DECISION NEEDED]** Aggregate stats storage: simple JSON on Vercel KV? SQLite? Or a free-tier service like Supabase?
- **[DECISION NEEDED]** Result card image generation method: html-to-canvas client-side, or a serverless function (Vercel Edge) that generates the PNG server-side?
- **[DECISION NEEDED]** Should the "Roast" card one-liner be pre-written (from a curated list) or AI-generated per session? AI-generated is funnier but adds latency and cost.
- **[TBD]** Exact XHS/WeChat sharing mechanics — can we trigger native share sheets from H5, or do we just provide "long press to save image" guidance?
