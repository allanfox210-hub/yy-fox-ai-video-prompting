# YY-Fox AI Video Prompting Skill

<p align="center">
  <img src="./assets/yuanying-logo.png" alt="YuanYing Visual Logo" width="260" />
</p>

<p align="center">
  <a href="./README.md">中文</a> &nbsp;|&nbsp; <strong>English</strong>
</p>

<p align="center">
  Cinema-Grade AI Video Prompt Engineering Agent Skill for <strong>Seedance 2.5 / Kling 3.0 / Veo 3.1 / Sora / Runway</strong><br/>
  Presented by <strong>YuanYing Visual (Chengdu, China · Visual Marketing &amp; Growth Service Provider with 20 Years of Video Expertise)</strong><br/>
  Authors: <strong>Allan (YY-Fox) &amp; Antigravity</strong>
</p>

---

## Why This Skill?

Most AI video prompts rely on vague adjectives like `cinematic`, `epic`, `very sad`, or `cool transition`—resulting in style drift, chaotic camera motion, and uncanny-valley human acting (sudden bulging eyes, exaggerated lip-sync, facial twitching, waxy plastic skin).

Built on **YuanYing Visual's 20 years of commercial filmmaking and visual marketing expertise**, this Agent Skill replaces guesswork with **production-grade directing, cinematography, editing, screenwriting, and sound design vocabulary**, paired with **strict De-AI-ifying human acting rules** and **model-specific syntax**.

---

## Before vs. After: Generic Prompt vs. YY-Fox Skill

| Dimension | ❌ Generic Prompt (Uncanny / Unpredictable) | ✅ With YY-Fox Skill (Production-Grade Control) |
|---|---|---|
| **Realistic Human Acting** | `A sad woman talks to the camera in a room, very cinematic, realistic face.` | `35mm lens medium close-up, slow dolly-in. Motivated warm desk lamp from frame-right. Understated naturalistic acting: relaxed eyelids, minimal eye movement, subtle micro-expressions, relaxed conversational speech with minimal jaw excursion and soft lip movement. Authentic unretouched skin with natural pores, 35mm film grain.` |
| **Seamless Transition** | `Cool transition from a moon to a coffee cup, smooth camera.` | `Graphic match cut: close-up of a glowing full moon centered in the dark sky seamlessly cuts to a round white porcelain coffee cup in the exact same screen position, maintaining identical circular framing.` |
| **Negative Guardrails** | None (or writing `don't open mouth wide` in positive prompt, triggering the Pink Elephant effect) | Dedicated Negative Prompt: `overacting, bulging eyes, wide-eyed shock, facial twitching, wide-open mouth while speaking, exaggerated jaw movement, plastic airbrushed skin, uncanny 3D CGI look` |

---

## Key Features

1. **Cinema-Grade Vocabulary**: 16 high-impact transitions (`Graphic Match Cut`, `Morphing Transition`, `Match on Action`, `Invisible Cut`, `Sound Bridge`, `J-Cut`, `Pull-back Reveal`, etc.), blocking & framing, camera moves & focal lengths, motivated lighting, dramatic pacing, and sound design.
2. **YY-Fox De-AI-ifying Human Performance Rules**: Eliminates the 4 biggest uncanny-valley giveaways—eye overacting, facial muscle twitching, over-enunciated lip-sync, and waxy/over-sharpened skin—with copy-ready positive anchors and Negative Prompt packs.
3. **Model-Specific Syntax Tuning**:
   - **Seedance 2.5**: 30s anti-collapse 3-module skeleton, 50-slot `@Image/@Video/@Audio` role binding, dedicated `{ } < > ( ) 【 】` audio/dialogue markers.
   - **Kling 3.0**: Up to 6-shot multi-shot syntax, `[Character A]` anchoring, P1–P4 lip-sync protocol, clean Negative Prompt rules.
   - **Veo 3 / 3.1**: Lead-in verb dialogue syntax, 8-second spoken budget, JSON schema to prevent concept/color bleed.
4. **Genre Shot Libraries & 4-Track Style Taxonomy**: Dedicated libraries for Short Dramas, Brand Commercials, Chinese Cultural Epics, and Social/UGC Hooks, plus anti-style-drift locks across **Live-Action, 2D Animation, 3D CG, and Stop-Motion/Mixed Media**.

---

## Installation & Usage

### Option 1: One-Line Install via `skills` CLI (Recommended)
```bash
npx skills add allanfox210-hub/yy-fox-ai-video-prompting
```

### Option 2: Git Clone into Local Agent Skills Directory (Antigravity / Claude Code / Codex)
```bash
git clone https://github.com/allanfox210-hub/yy-fox-ai-video-prompting.git ~/.agents/skills/yy-fox-ai-video-prompting
```

### Option 3: Download the Formatted PDF Handbook
For directors, editors, and video creators who want a standalone reference guide, download the **YuanYing Video Production Experience & Advanced Vocabulary Handbook (PDF)** from **[Releases](https://github.com/allanfox210-hub/yy-fox-ai-video-prompting/releases)**.

---

## Repository Structure

```text
yy-fox-ai-video-prompting/
├── SKILL.md                             # Core Agent Skill entry, workflow & mandatory directing rules
├── README.md                            # Chinese README
├── README_EN.md                         # English README
├── LICENSE                              # MIT License
├── assets/
│   └── yuanying-logo.png                # YuanYing Visual Logo
└── references/
    ├── 01-cinematography-editing.md     # Editing, directing, camera/lens, lighting, pacing & sound
    ├── 02-human-realism-rules.md        # De-AI-ifying human performance rules & prompt blocks
    ├── 03-model-syntax.md               # Seedance 2.5 / Kling 3.0 / Veo 3.1 syntax cheat sheet
    └── 04-genres-and-styles.md          # Genre shot libraries, 4-track style taxonomy & templates
```

---

## About YuanYing Visual (元映视觉)

**YuanYing Visual (元映视觉)** is a **visual marketing & growth service provider based in Chengdu, China**, backed by **20 years of hands-on video production and filmmaking expertise**. We combine cinema-grade visual storytelling with modern AI video production workflows to drive measurable brand growth.

### Business Inquiries
- **Services**: Brand Commercial Films · Custom AI Video Workflows · Visual Marketing Growth
- **Contact**: WeChat `16100561` | Email `allanfox210@gmail.com`

---

- **Authors**: Allan (YY-Fox) & Antigravity
- **License**: [MIT License](./LICENSE) — Stars, Forks, and contributions are welcome!
