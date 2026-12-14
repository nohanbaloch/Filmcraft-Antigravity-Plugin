---
name: filmcraft-previs-handoff
description: Bridge Filmcraft pre-production shot lists and storyboard prompts into video editing timelines (filmcraft-editor) or 3D previs scenes (blender). Use when moving from pre-production planning into animatics or 3D blocking.
---

# Filmcraft Previs Handoff

Transfer Filmcraft shot lists, durations, and storyboard assets into downstream editing or 3D pre-visualization tools.

## Workflow

1. **Extract Shot & Storyboard Data**
   - Call `get_project_summary` and `get_shot_list` to get ordered shots, `durationSeconds`, `lensMm`, `shotSize`, `cameraAngle`, and `cameraMovement`.
   - Optionally call `generate_storyboard_prompts` if visual descriptions or generated storyboard frames are needed.

2. **Handoff to `filmcraft-editor` (Animatic / Rough Cut)**
   - Inspect the editor state with `project_inspect` / `sequence_inspect`.
   - Import generated storyboard images or audio stems with `media_import`.
   - Place each shot on the timeline in order using `durationSeconds` as clip duration so the animatic matches the planned runtime.

3. **Handoff to `blender` (3D Camera Blocking)**
   - Map each shot's `lensMm` to the Blender camera focal length, `cameraAngle` to camera pitch/height, and `cameraMovement` to keyframed camera motion paths via `execute_blender_code`.
   - Use `render_viewport_to_path` to export previs stills for review.
