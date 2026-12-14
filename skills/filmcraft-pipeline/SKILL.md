---
name: filmcraft-pipeline
description: Orchestrate a complete film pre-production workflow in Filmcraft from initial concept and logline through screenplay, shot list, storyboards, stripboard, and call sheets. Use when taking a film idea end-to-end.
---

# Filmcraft Pipeline

Guide a film project from initial concept to a shoot-ready pre-production package with clear checkpoints between phases.

## Phases & Checkpoints

1. **Phase 1 — Project & Story Bible**
   - Create project (`create_project`), define core characters (`upsert_character`), and establish key locations (`upsert_location`).
   - *Checkpoint*: Confirm logline, cast list, and locations with the user before drafting.

2. **Phase 2 — Screenplay**
   - Draft scenes in Fountain format (`screenplay_scene_writer` / `upsert_scene` / `parse_fountain_script`) and verify with `export_fountain_script`.
   - *Checkpoint*: Confirm scene flow, page count, and locked scenes before shot listing.

3. **Phase 3 — Shot List & Storyboards**
   - Build scene-by-scene camera coverage (`add_shot`, `get_shot_list`) budgeted against `targetRuntimeMinutes`.
   - Generate storyboard prompts (`generate_storyboard_prompts`) and optionally render frames via `image-generator`.
   - *Checkpoint*: Confirm coverage and visual framing.

4. **Phase 4 — Schedule & Call Sheets**
   - Generate the shooting stripboard (`export_stripboard`), plan shoot days, and create/export call sheets (`create_call_sheet`, `export_call_sheet_markdown`).

Keep responses concise at each checkpoint and only advance when the user approves or requests the next phase.
