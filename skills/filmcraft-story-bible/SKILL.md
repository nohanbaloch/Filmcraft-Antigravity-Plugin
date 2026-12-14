---
name: filmcraft-story-bible
description: Build and maintain a Filmcraft project's story bible (logline, characters, and locations) before or alongside screenplay drafting. Use when starting a new film project, developing character arcs, or cataloging filming locations.
---

# Filmcraft Story Bible

Establish canonical project metadata, characters, and locations in Filmcraft so downstream scenes, shot lists, and storyboard prompts stay consistent.

## Workflow

1. **Initialize or Load Project**
   - Check existing projects with `list_projects`.
   - Create a new project with `create_project` (`title`, `logline`, `genre`, `format`: `feature | short | series_episode | commercial | documentary`, `aspectRatio`, optional `targetRuntimeMinutes`).
   - For existing projects, inspect current state via `get_project_summary` or the `filmcraft://project/{projectId}` resource.

2. **Define Canonical Characters (`upsert_character`)**
   - Record every speaking or featured character with `name`, `role` (`lead | supporting | minor | extra`), `description` (visual + personality traits), `arc`, `castActor`, and `wardrobeNotes`.
   - Keep `description` concrete and visual so `generate_storyboard_prompts` produces consistent character appearances.

3. **Define Canonical Locations (`upsert_location`)**
   - Record each setting with `name`, `intExt` (`INT | EXT | INT/EXT`), `timeOfDayDefault`, `address`, `notes` (lighting, atmosphere, set dressing), and `permitsRequired`.
   - Match `name` to how it will appear in Fountain sluglines (e.g., `DINER` for `INT. DINER - NIGHT`).

4. **Verify Consistency**
   - Call `get_project_summary` after updates to confirm character/location counts and ensure no duplicate slugified IDs were created unintentionally.
