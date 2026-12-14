---
name: filmcraft-gaming-editor
description: Edit and structure gaming YouTube videos using top creator retention, pacing, sound design, and visual comedy techniques, integrated with Filmcraft beat sheets and filmcraft-editor timeline tools. Use when editing gameplay footage, challenge videos, commentary, or gaming highlights.
---

# Filmcraft Gaming Video Editor

Structure and edit gaming videos using high-retention creator workflows, combining tight pacing, audio-first cutting, and `filmcraft-editor` timeline automation.

## 1. Retention & Story Structure

- **0:00–0:30 Cold Open (Hook First)**: Start in-media-res with the highest-stakes moment, a bold challenge premise, or a cliffhanger tease. Cut all "hey guys, welcome back" intros and logo bumpers.
- **Setup -> Escalation -> Climax -> Outro**: Treat the gameplay session as a narrative arc rather than a chronological VOD dump. If scripting or outlining a challenge/essay video, map chapters as scenes in `filmcraft` (`create_project`, `upsert_scene`).
- **Ruthless Dead-Air Trimming**: Remove silences, loading screens, and filler pauses (>0.3–0.5s) unless holding a beat intentionally for comedic timing.

## 2. Pacing, Cuts & Pattern Interrupts

- **4–8 Second Visual Cadence**: Break up static gameplay or talking-head segments every 4–8 seconds with a deliberate change:
  - **Punch-in / Scale Jump**: 110%–130% crop on facecam or key action for emphasis and punchlines.
  - **J-Cuts & L-Cuts**: Lead into the next clip with commentary or SFX (`J-cut`), or let reaction audio trail over the next visual (`L-cut`) to keep momentum seamless.
  - **HUD & Mechanic Zooms**: Zoom directly into minimaps, health bars, loot drops, or kill-feeds when referencing them so mobile viewers can read them effortlessly.
  - **Speed Ramps**: Accelerate repetitive travel/grinding (200%–800%) with subtle motion blur and riser SFX, snapping back to 100% on impact.

## 3. Sound Design & Mix Hierarchy

1. **Voice / Commentary**: Clear, compressed, front-and-center (target ~-14 LUFS overall).
2. **Music Bed**: Match track energy to the beat; duck 12–18 dB under speech. Hard-cut music to dead silence right before a sudden fail or deadpan joke.
3. **SFX Punctuation**: Layer subtle whooshes on text/zoom transitions, risers into clutch plays, and impact/sting SFX on comedic beats.

## 4. Captions & On-Screen Graphics

- Use punchy, 1–3 word dynamic captions only for key callouts, fast banter, or comedic moments—avoid wall-of-text subtitles.
- Keep captions in the lower-third safe zone without covering essential game HUD elements.

## 5. Timeline Workflow (`filmcraft-editor`)

1. Inspect the open project and sequences with `project_inspect` and `sequence_inspect`.
2. Import gameplay recordings, facecam, music, and SFX stems with `media_import`.
3. Discover available edit operations via `command_list`, then execute cuts, trims, speed changes, and track adjustments using `command_run` or `command_batch`.
4. Verify pacing, framing, and caption placement with `render_frame` and `render_preview`.
