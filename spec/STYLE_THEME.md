# REPLACED (末位淘汰) — Style & Theme Specification

## Brand Direction

- **Personality**: Minimal, deadpan, slightly unsettling, professional, hand-drawn warmth
- **Inspiration**:
  - Excalidraw (hand-drawn sketch aesthetic, wobbly borders, informal feel)
  - Notion (clean whitespace, typography-driven, no visual noise)
  - Corporate HR documents (for the result card — clinical, official-looking)
  - 强子 IP (the Tibetan fox character — deadpan expression, casual streetwear, cold humor)
- **Tone Spectrum**: The UI oscillates between two moods:
  - **During gameplay**: Warm, sketchy, hand-drawn — like a whiteboard brainstorm. Reduces anxiety.
  - **Result card / verdict**: Cold, corporate, clinical — like an actual HR evaluation. Maximizes impact.

## Character: 强子 (Qiangzi) — The Interviewer

- **Visual**: Tibetan fox in blue t-shirt + grey hoodie + light blue jeans. Square head, droopy eyes, tiny nose, perpetually unimpressed expression.
- **Usage**:
  - Avatar displayed at ~48x48px during interview questions and reactions
  - Hero size (~200px) on landing page and verdict screen
  - Small icon (~24px) on result card
- **Expression states** (if variants are available):
  - Default: deadpan (the uploaded image)
  - [FUTURE] Thinking: slight squint
  - [FUTURE] Judging: one eyebrow raised
  - For prototype: use the single default image for all states

## Color Palette

```
Primary:        #1A1A1A  (near-black — text, strong elements)
Secondary:      #6C6C6C  (medium gray — secondary text, borders)
Background:     #FAFAFA  (warm off-white — page background)
Surface:        #FFFFFF  (pure white — cards, input areas)
Accent Blue:    #4A90D9  (muted blue — from 强子's t-shirt; used for links, timer, interactive)
Accent Warm:    #D4A574  (sandy tan — from 强子's fur; used sparingly for warmth)

Timer Warning:  #E8A838  (amber — timer at 30%)
Timer Danger:   #D94444  (red — timer at 10%)

Verdict Hired:  #2D8B4E  (forest green — HIRED badge)
Verdict Lost:   #C93545  (deep red — REPLACED stamp)

Muted:          #B0B0B0  (light gray — placeholders, disabled states)
Border:         #E0E0E0  (very light gray — card borders, dividers)
```

## Typography

- **Primary Font**: `"LXGW WenKai"` (霞鹜文楷) — a free, open-source Chinese font with a hand-written, calligraphic quality that matches the Excalidraw aesthetic. Fallback: `"Noto Sans SC", "PingFang SC", sans-serif`.
- **Monospace / English**: `"Comic Neue"` or `"Virgil"` (Excalidraw's font) for English text and numbers. Fallback: `"Segoe UI", sans-serif`.
- **Headings**:
  - H1 (hero): 28px, weight 700, #1A1A1A. Used only on landing page.
  - H2 (section): 20px, weight 600, #1A1A1A. Block transitions, verdict.
  - H3 (card title): 16px, weight 600, #1A1A1A. Company/opponent names.
- **Body**: 15px, weight 400, #1A1A1A, line-height 1.6. Main text, question text, answers.
- **Caption**: 13px, weight 400, #6C6C6C, line-height 1.4. Timestamps, hints, character count.
- **Boss Dialogue**: 15px, weight 400, #1A1A1A, but wrapped in a chat bubble with Accent Warm background (#D4A574 at 15% opacity).

## Component Styling

### General
- **Border Radius**: 8px for cards, 12px for buttons, 20px for chat bubbles
- **Shadows**: Very subtle — `0 1px 3px rgba(0,0,0,0.06)` for cards. No heavy shadows.
- **Spacing Scale**: Comfortable — 16px base unit. Padding: 16px (cards), 24px (sections), 32px (between major blocks).
- **Borders**: 1.5px solid, slightly rough/wobbly effect if possible (Excalidraw feel). If CSS doesn't support wobble easily, use straight 1px borders with #E0E0E0.

### Excalidraw-Style Elements
- **Card borders**: Use `border: 1.5px solid #1A1A1A` with `border-radius: 3px` (sharper than typical, mimicking hand-drawn rectangles). Consider using an SVG filter for a slight wobble effect.
- **Underlines**: Instead of `border-bottom`, use a hand-drawn wavy SVG underline for emphasis.
- **Arrows and connectors**: If any flow indicators are needed, use SVG arrows in Excalidraw style (slightly curved, hand-drawn).
- **Background texture**: Optional very subtle paper/grain texture on the background. Can be a CSS noise pattern at 3-5% opacity.

### Specific Components

**Selection Cards (company, opponent):**
```
Background: #FFFFFF
Border: 1.5px solid #1A1A1A
Border-radius: 3px
Padding: 16px
Min-height: 80px
Hover/Active: background shifts to #F5F0E8 (warm tint)
Selected: border becomes 2.5px, background #F5F0E8, small checkmark icon top-right
```

**Text Input (role input):**
```
Background: #FFFFFF
Border: 1.5px solid #E0E0E0
Border-radius: 3px
Padding: 12px 16px
Font: 15px LXGW WenKai
Placeholder color: #B0B0B0
Focus: border-color #4A90D9, subtle blue glow
```

**Answer Textarea:**
```
Background: #FFFFFF
Border: 1.5px solid #E0E0E0
Border-radius: 3px
Padding: 16px
Min-height: 120px (expands with content)
Font: 15px LXGW WenKai
Resize: vertical only
```

**Timer Bar:**
```
Height: 4px
Background track: #E0E0E0
Fill: #4A90D9 → #E8A838 (at 30%) → #D94444 (at 10%)
Border-radius: 2px
Transition: smooth linear decrease
Position: top of question view, full width
```

**Chat Bubble (强子 dialogue):**
```
Background: rgba(212, 165, 116, 0.12)  /* Accent Warm at 12% */
Border: 1px solid rgba(212, 165, 116, 0.3)
Border-radius: 16px 16px 16px 4px  /* tail on bottom-left */
Padding: 12px 16px
Max-width: 85%
Font: 15px, #1A1A1A
```

**Primary Button ("开始面试", "提交", "下一题"):**
```
Background: #1A1A1A
Color: #FFFFFF
Border: none
Border-radius: 12px
Padding: 14px 32px
Font: 16px, weight 600
Hover: background #333333
Active: scale(0.97)
```

**Secondary Button ("再来一局", "保存图片"):**
```
Background: transparent
Color: #1A1A1A
Border: 1.5px solid #1A1A1A
Border-radius: 12px
Padding: 14px 32px
Font: 16px, weight 500
Hover: background #F5F0E8
```

**Verdict Badge — HIRED:**
```
Display: inline-block
Background: #2D8B4E
Color: #FFFFFF
Font: 24px, weight 700
Padding: 8px 24px
Border-radius: 4px
Letter-spacing: 2px
```

**Verdict Badge — REPLACED:**
```
Display: inline-block
Background: transparent
Color: #C93545
Font: 24px, weight 700
Border: 3px solid #C93545
Padding: 8px 24px
Border-radius: 4px
Transform: rotate(-3deg)  /* stamped look */
Letter-spacing: 2px
```

**Result Card:**
```
Width: 340px (mobile) / 400px (desktop)
Aspect ratio: 3:4 portrait
Background: #FFFFFF
Border: 2px solid #1A1A1A
Border-radius: 3px
Padding: 24px
Box-shadow: 4px 4px 0 #1A1A1A  /* hard shadow, Excalidraw style */
```

### Side-by-Side Answer Reveal
```
Container: flexbox row (desktop) / column (mobile <640px)
Left panel: 
  Label "你的回答" in #4A90D9
  Text in #1A1A1A
  Background: #FFFFFF
  Border-left: 3px solid #4A90D9
  Padding: 16px
Right panel:
  Label "AI 的回答" in #6C6C6C  
  Text in #1A1A1A
  Background: #F8F8F8
  Border-left: 3px solid #B0B0B0
  Padding: 16px
Divider: 1px solid #E0E0E0 (or 16px gap)
```

## Animations & Transitions

- **Page transitions**: Fade-in (200ms ease-in-out). No slide animations.
- **Question appear**: Text types in character-by-character (40ms per char for Chinese, simulating typing)
- **AI answer reveal**: Word-by-word fade (50ms per word, opacity 0→1)
- **Timer bar**: Linear shrink, CSS transition
- **Verdict reveal**: Scale up from 0.8→1.0 with a slight bounce (300ms). For REPLACED, add the stamp rotation.
- **Boss reaction**: Fade in after a 0.5s delay post-answer reveal
- **Deliberation**: 强子 avatar with a subtle pulse animation (scale 1.0↔1.02, 1.5s loop)
- **Card save**: Brief flash animation on the card when "保存" is tapped (confirm action)

## Dark Mode

Not for prototype or MVP. The Excalidraw sketch aesthetic works best on light backgrounds. Dark mode would require rethinking the entire visual language. Mark as [FUTURE].

## Responsive Breakpoints

- **Mobile-first** (default): 320px-640px. Single column. Cards stack vertically. Answer comparison stacks vertically.
- **Tablet**: 641px-1024px. Side-by-side answer comparison becomes horizontal.
- **Desktop**: 1025px+. Centered content container with max-width 640px (keeps the intimate, mobile-app feel even on large screens). This is intentional — the game should feel like a phone experience even on desktop.

## Asset Requirements

- **强子 avatar**: The uploaded PNG, cropped to head + upper body. Need 3 sizes:
  - 48×48px (inline with questions)
  - 96×96px (verdict screen, result card)
  - 200×200px (landing page hero)
  - All with transparent background
- **Favicon**: 强子 head only, 32×32px
- **OG image**: 1200×630px for social media link previews. 强子 + game title + "你的岗位，AI也在面试"
- **[FUTURE]** Additional 强子 expression variants
