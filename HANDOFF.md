# Handoff: The Coding Monster — pilot pipeline

## Goal
Build the production pipeline for **The Coding Monster**, a faceless short-video channel that teaches coding in a fun way. Target platforms: YouTube Shorts, TikTok, Reels. The owner (Irfan, a senior web engineer) publishes manually; the pipeline only has to produce a finished MP4.

**This is a pilot.** Deliver one episode end to end, then stop for review. Do not build episode 002 or extra tooling until the pilot is approved.

## Decisions already made
| Area | Decision |
|---|---|
| Source of truth | Git repo on Irfan's **personal** GitHub account (not a Wego org repo) |
| Video engine | **Remotion** (React). Free license for individuals. |
| Voice | **edge-tts** (Python, `pip install edge-tts`) as the initial engine |
| Language | **Bahasa Indonesia** for narration, captions and on-screen text. Code keywords stay as-is; variable names and comments in code samples may be Indonesian when that reads more naturally. |
| Voice candidates | `id-ID-ArdiNeural` (male) or `id-ID-GadisNeural` (female) — audition both, then lock one |
| Format | 1080×1920 vertical, 30 fps, 30–60 s per episode |
| Rendered video | Not committed to Git. `out/` is gitignored; MP4 delivered as a GitHub Actions artifact (later: Drive or Releases) |
| Publishing | Manual, by Irfan |

## Repo layout
```
coding-monster/
  brand/              monster SVG + expressions, colors, fonts
  src/
    components/       Monster, CodeBlock, Caption, Transition
    Root.tsx          registers one Composition per episode
  scripts/
    tts.py            the ONLY file that talks to a speech engine
  tts.config.json     engine + voice + rate
  videos/
    001-<slug>/
      storyboard.md   human-reviewed script (see template)
      Video.tsx       episode composition
      voice.mp3       generated, committed
      voice.srt       generated word timings, committed
  .github/workflows/render.yml
  out/                gitignored
```

## Pipeline
1. **Storyboard** — write `videos/NNN-slug/storyboard.md`. Irfan approves it before any code.
2. **Voice** — `scripts/tts.py` reads each scene's narration, calls edge-tts, writes `voice.mp3` + `voice.srt`.
3. **Build** — `Video.tsx` uses shared components; scene lengths and caption/code highlights are driven by the subtitle timings, never hard-coded guesses.
4. **Render** — GitHub Actions on push: install deps, run TTS if audio is missing, `npx remotion render`, upload the MP4 as a workflow artifact.
5. **Review & publish** — Irfan downloads, reviews, uploads manually.

## storyboard.md template
```markdown
---
id: 001
slug: variables
title: "Variabel itu cuma kotak berlabel"
duration_target: 45s
voice: id-ID-ArdiNeural
---
## Hook (0–2 s)
Narration: ...
Visual: monster expression + one bold line on screen

## Scene 1
Narration: ...
Visual: ...
Code:
```js
let camilan = "kue";
```

## Outro / CTA
Narration: ...
```

## Constraints
- **TTS is swappable.** Only `scripts/tts.py` + `tts.config.json` know about edge-tts. Moving to Azure Speech or ElevenLabs must not touch episodes.
- **edge-tts caveats:** unofficial Microsoft endpoint, can break without notice; commercial-use licensing is unclear. Acceptable for the pilot; plan to move to a paid Azure Speech key (same neural voices) if the channel monetizes.
- **Commit generated audio** so old episodes still render if edge-tts breaks.
- **The mascot is original.** No resemblance to existing characters, logos, or brands.
- Sandbox agents may not reach Microsoft's TTS endpoint or download Remotion's headless browser — rely on GitHub Actions for TTS + render.
- Keep code simple: one composition per episode, shared components, no CMS or database.

## Pilot definition of done
- [ ] Repo scaffolded with the layout above
- [ ] Original monster with 4–5 expressions (neutral, excited, confused, "bug!", proud)
- [ ] Episode 001 storyboard written and approved by Irfan
- [ ] `voice.mp3` + `voice.srt` generated via edge-tts
- [ ] Word-by-word captions synced to the subtitle timings
- [ ] GitHub Actions renders a 1080×1920 MP4 artifact on push
- [ ] Short README: how to add an episode, how to swap the TTS engine

## Open questions for Irfan
1. Voice: Ardi (male) or Gadis (female)? Audition both before locking — it becomes the channel's identity.
2. Pilot topic and target audience (absolute beginners vs. junior devs)?
3. Visual style: colors and the monster's personality.
4. Background music: none for the pilot, or a royalty-free track?

## Notes for Indonesian narration
- Write narration in casual spoken Indonesian (aku/kamu, "nah", "gampang kan?"), not textbook formal — it suits the fun tone.
- Tech terms (variable, function, loop, bug) can stay in English where Indonesian devs actually say them that way; check the TTS pronounces them acceptably and respell phonetically in the narration if not.
- Indonesian sentences run longer than English; keep each caption to ~5 words so it fits the vertical frame.
