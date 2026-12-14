---
name: filmcraft-shot-director
description: Break down Filmcraft scenes into coverage-complete camera shot lists with framing, angles, movement, lenses, and runtime budgeting. Use when planning cinematography or building shot lists.
---

# Filmcraft Shot Director

Translate written Filmcraft scenes into structured, shootable camera coverage.

## Workflow

1. **Review Scene & Runtime Target**
   - Call `get_project_summary` to inspect `targetRuntimeMinutes`, `aspectRatio`, and scene summaries/scripts.
   - Call `get_shot_list` (optionally filtered by `sceneId`) to see existing shots.

2. **Plan Scene Coverage (`add_shot`)**
   - Use standard shot numbering per scene (`1A`, `1B`, `1C`, etc.).
   - Cover key dramatic beats with intentional progression:
     - Establish geography (`ELS`, `LS`, `MLS`)
     - Dialogue/interaction (`TWO_SHOT`, `OTS`, `MS`, `MCU`)
     - Emotional emphasis & story details (`CU`, `ECU`, `POV`, `INSERT`)
   - Specify exact parameters:
     - `shotSize`: `ECU | CU | MCU | MS | MLS | LS | ELS | OTS | POV | TWO_SHOT | INSERT`
     - `cameraAngle`: `eye_level | high | low | dutch | birds_eye | worms_eye`
     - `cameraMovement`: `static | pan | tilt | dolly | track | crane | handheld | steadicam | drone`
     - `lensMm`, `durationSeconds`, `audioNotes`, `lightingNotes`, `status` (`planned | setup | completed`).

3. **Refine & Budget Runtime (`update_shot`, `get_shot_list`)**
   - Update framing, lenses, or status on set with `update_shot`.
   - Compare `totalDurationSeconds` from `get_shot_list` against `targetRuntimeMinutes` and trim or tighten pacing if the cut runs long.
