---
name: replit-video-animation
description: Guide users through building programmatic promo videos, motion graphics, and animated explainers on Replit using React-based animation, site assets, and Replit Agent. Use this skill whenever the user wants to create a marketing video, product demo, animated explainer, motion graphic, or promo clip — especially when they want to use their existing brand assets, website code, or design system. Trigger for phrases like "make a promo video", "animate my landing page", "create a product demo", "build a motion graphic", or "export an MP4 from Replit".
---

# Replit Video Animation Skill

This skill helps Claude act as a director and technical guide for building **programmatic promo videos on Replit** — using React-based animation rather than generative AI video tools like Sora or Runway.

## Core Concept: Video as Code

Replit's animation stack is **code-driven**, not pixel-based. This means:
- Videos are built as React components with keyframed animations
- Brand tokens, design systems, and production components can be pulled in directly
- Individual elements can be changed surgically ("move this text," "change this hex") without re-rendering from scratch
- Output is deterministic and version-controlled

This is the key selling point over generative tools — **100% brand fidelity and surgical control**.

---

## Step 1: Project Setup on Replit

Guide the user to:

1. Open Replit and create a new **App** (formerly called a Repl)
2. In the prompt or App tab, select **Animation** — or simply include the word "video" or "animation" in their initial prompt to Replit Agent
3. Confirm the stack is React-based (Replit Agent handles this automatically for animation projects)

**System dependencies:** If the user needs programmatic rendering via MoviePy or OpenCV (for batch/templated videos), ensure `ffmpeg` is listed in `replit.nix`:
```nix
deps = [ pkgs.ffmpeg ];
```

**Large assets** (raw footage, high-res images) → use **App Storage** (GCS-backed object storage) rather than the Repl's file system.

---

## Step 2: Bringing in Outside Assets

Help the user get their brand materials into the project:

### From a website
- Provide the site URL to Replit Agent — it can scrape copy, extract color palettes, and take screenshots for visual context
- Say: *"Here's our website URL: [url]. Extract the brand colors, fonts, and key copy for a 30-second promo video."*

### From design files / decks
- Drag and drop screenshots of Figma frames, slide decks, or UI mockups directly into the Replit Agent chat
- These act as visual reference for layout and motion direction

### From existing videos
- Upload a reference clip to **Google AI Studio**
- Ask it to describe the motion in technical detail (easing curves, timing, transitions)
- Paste that description as a technical prompt for Replit Agent

### Asset best practices
- Use logos with **transparent backgrounds** (PNG) for clean layering
- Export icons as SVG where possible for resolution independence
- Keep color tokens as CSS variables or a `theme.js` file so they're easy to update globally

---

## Step 3: Building the Video

### Initial prompt structure
Give Replit Agent a storyboard-style prompt:

```
Create a 30-second promo video for [product] with 3 scenes:
1. Hero: [product name] with animated tagline on dark background
2. Feature highlight: 3 icons animate in with labels
3. CTA: "Try it free" button pulses with URL

Brand: Primary #6C47FF, font Inter, logo attached.
Export target: 1080p MP4 at 60fps.
```

### Using "Enhance Prompt"
If the user has a rough idea, use Replit's **Enhance Prompt** feature to expand it into a multi-scene storyboard before generation begins.

### Surgical iteration (preferred over full regeneration)
Once a draft exists, make targeted edits rather than regenerating:
- *"Change the background hex to #0A0A0A"*
- *"Move the headline text box 20px down"*
- *"Make the feature icons animate in with a stagger delay of 0.15s"*
- *"Make this scene feel more high-energy — faster cuts, bolder typography"*

Vague creative direction works too: *"make it more epic"*, *"make it feel premium"*

---

## Step 4: Advanced Patterns

### Audio / Voiceover
- Use the **ElevenLabs API connector** in Replit for AI-generated voiceovers
- Sync audio timing with scene transitions programmatically via timestamps in the React animation timeline

### Batch / Templated Videos (high volume)
For generating many variants (e.g., personalized ads):
- Use a **Python Repl** with **MoviePy** or **OpenCV**
- Build a template with variable slots (name, logo, CTA text)
- Loop over a CSV or JSON dataset to render at scale

### Publishing as a landing page
- Replit videos can be **published as a standalone URL**
- The animated React project doubles as an interactive landing page — no separate hosting needed

---

## Step 5: Export

From the Replit **Preview pane**:
- Export as **MP4**
- Target: **1080p, 60fps**
- For social: crop to 9:16 (Stories/Reels) or 1:1 (feed) as a separate export variant

---

## Quick Reference: Prompt Templates

For a full library of copy-paste prompts covering entrances, loops, transitions, text effects, vibe direction, and export formats — see `references/animation-prompts.md`.

Common starting points:

| Goal | Prompt |
|---|---|
| Start from website | "Go to [URL]. Extract brand colors, fonts, and key copy. Build a 30s promo." |
| Start from Figma | "Here's a screenshot of our design. Animate this layout as a 15s loop." |
| Iterate a scene | "Scene 2 feels slow. Tighten animation timing and reduce delays by 30%." |
| Add audio | "Add a voiceover using ElevenLabs. Script: [text]. Sync to scene transitions." |
| Export variant | "Create a 9:16 version of this for Instagram Reels." |
| Creative direction | "This feels too safe — make it more high-energy and cinematic." |

---

## Common Issues

**Agent regenerates too much on edits** → Be more specific: reference element names or scene numbers rather than describing the whole video again.

**Assets look off-brand** → Import your actual CSS variables or Tailwind config file into the Repl so the Agent pulls tokens directly.

**Video stutters on export** → Ensure animations use `transform` and `opacity` (GPU-accelerated) rather than `top`/`left` or `width`/`height`.

**Large files slow down the Repl** → Move raw assets to App Storage and reference via URL rather than bundling in the project.
