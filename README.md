# replit-video-companion

A skill for AI coding assistants (Claude, Cursor, Copilot, etc.) that helps you build programmatic video animations in Replit Agent — faster, with better results.

## What this is

Replit Agent can build surprisingly good video animations from prompts, but getting consistent, high-quality output requires knowing what language to use and what pitfalls to avoid. This skill packages up that knowledge as a reusable reference.

It includes:
- A `SKILL.md` with workflow guidance and common failure modes
- A `references/animation-prompts.md` with copy-paste prompt templates for specific animation behaviors

## How to use it

### With Claude / Claude Code

Point Claude at the raw SKILL.md URL and ask it to follow the skill:

```
Read and follow this skill: https://raw.githubusercontent.com/keelanbm/replit-video-companion/main/SKILL.md
```

Or add it to your `CLAUDE.md` to apply it automatically to a project.

### With Cursor

Add the raw URL to your `.cursorrules` or reference it in a prompt:

```
Follow the guidance in: https://raw.githubusercontent.com/keelanbm/replit-video-companion/main/SKILL.md
```

### With skills.sh (if supported)

```bash
npx skills add keelanbm/replit-video-companion
```

## What's inside

### SKILL.md

The main skill file. Covers:
- How to set up a video animation project in Replit
- The most important rule: never use CSS animations or Tailwind animation classes in rendered video
- How to structure scenes and manage timing
- When to break components into separate files
- Iteration workflow

### references/animation-prompts.md

A library of prompt templates organized by animation type:

- **Entrance animations** — fades, slides, spring physics (with and without bounce)
- **Text effects** — typewriter, word-by-word, counters, scale reveals
- **Looping animations** — pulse, float, seamless loops
- **Scene transitions** — cross-fade, wipe, slide, 3D flip
- **3D transforms** — tilt, Y-axis rotation, perspective setups
- **Stagger patterns** — item-by-item, output lines, grid entrances
- **Emphasis** — shake, glow pulse, CTA entrances
- **Timing & choreography** — ease vocabulary, delays, scene duration control
- **Vibe prompts** — creative direction that Agent interprets well
- **Brand assets** — pulling in logos, colors, and copy from URLs or files
- **Export formats** — MP4, square, vertical, GIF

## Contributing

PRs welcome — especially new prompt templates that produce reliably good results, or corrections to anything that doesn't work as described.

## License

MIT
