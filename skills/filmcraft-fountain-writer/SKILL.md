---
name: filmcraft-fountain-writer
description: Draft, revise, import, and export Fountain-formatted screenplays in Filmcraft. Use when writing scenes, importing .fountain scripts, or exporting a project's screenplay.
---

# Filmcraft Fountain Writer

Draft and maintain Fountain screenplays synchronized with Filmcraft's structured scene breakdown.

## Workflow

1. **Check Existing Context**
   - Call `get_project_summary` to review existing characters, locations, and scene numbers before drafting.

2. **Drafting Individual Scenes**
   - Use the `screenplay_scene_writer` prompt (`premise`, `characters`, `tone`) or write directly in valid Fountain format:
     - Standard uppercase sluglines: `INT. LOCATION - DAY` or `EXT. LOCATION - NIGHT`.
     - Uppercase character cues matching `upsert_character` names.
     - Crisp, visual, present-tense action lines.
   - Save or update individual scenes with `upsert_scene` (`sceneNumber`, `slugline`, `intExt`, `locationName`, `timeOfDay`, `summary`, `scriptContent`, `pageCountEighths`, `characters`, `props`, `wardrobe`, `vfxSfxNotes`, `status`: `draft | locked | shot`).
   - Estimate `pageCountEighths` realistically (1 page ≈ 8 eighths ≈ ~55 lines of formatted script).

3. **Bulk Import (`parse_fountain_script`)**
   - Pass full Fountain text to `parse_fountain_script`.
   - Set `replaceExistingScenes: false` to append/update, or `true` to replace all scenes.
   - Note that `parse_fountain_script` auto-registers newly discovered characters and locations; enrich them afterward with `upsert_character` and `upsert_location`.

4. **Export (`export_fountain_script`)**
   - Call `export_fountain_script` to generate a clean `.fountain` screenplay document from the project's ordered scenes.
