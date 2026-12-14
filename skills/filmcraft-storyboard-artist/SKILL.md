---
name: filmcraft-storyboard-artist
description: Generate structured storyboard prompts from Filmcraft shot lists and optionally render storyboard frames using image generation. Use when visualizing shots or building storyboards.
---

# Filmcraft Storyboard Artist

Turn Filmcraft shot lists into visually consistent storyboard prompts and rendered frames.

## Workflow

1. **Verify Shot List & Project Style**
   - Call `get_project_summary` to confirm `aspectRatio`, `genre`, character descriptions, and location notes.
   - Call `get_shot_list` to ensure the target scene has planned shots.

2. **Generate Structured Prompts (`generate_storyboard_prompts`)**
   - Call `generate_storyboard_prompts` with `projectId` and optional `sceneId`.
   - Review the returned `frames` (composition, lens, angle, lighting, action) for visual continuity across consecutive shots.

3. **Render Frames (Optional)**
   - If the user wants visual storyboard images, invoke the `image-generator` subagent for each frame (or key frames), passing:
     - The generated prompt from `generate_storyboard_prompts`
     - The project's `aspectRatio`
     - Consistent style direction (e.g., monochrome charcoal storyboard sketch, or cinematic color keyframe)
   - Save and organize rendered frames by scene and shot number (e.g., `storyboards/<projectId>/scene-<num>-shot-<shotNumber>.png`) and present an indexed summary.
