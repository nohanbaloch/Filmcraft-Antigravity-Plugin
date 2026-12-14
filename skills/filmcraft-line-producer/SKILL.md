---
name: filmcraft-line-producer
description: Optimize shooting schedules with stripboards and generate production call sheets in Filmcraft. Use when scheduling shoot days, grouping scenes by location, or creating call sheets.
---

# Filmcraft Line Producer

Organize Filmcraft scenes into efficient shooting days and produce formatted production call sheets.

## Workflow

1. **Audit Production Elements**
   - Call `get_project_summary` to review all scenes, `pageCountEighths`, locations (`intExt`, `permitsRequired`), and characters (`castActor`).

2. **Generate Shooting Stripboard (`export_stripboard`)**
   - Call `export_stripboard` to group scenes by `INT/EXT`, `timeOfDay`, and `locationName`.
   - Recommend shoot-day groupings that minimize company moves, cluster night shoots, and respect `pageCountEighths` daily capacity (typically 3-5 pages/day for narrative).

3. **Create Call Sheets (`create_call_sheet`)**
   - For each shoot day, call `create_call_sheet` with:
     - `shootDate` (`YYYY-MM-DD`), `dayNumber`, `title`, `generalCallTime` (e.g., `07:00`)
     - `locationId` / `locationName`, `weatherNotes`, `hospitalInfo`
     - `sceneIds` scheduled for that day
     - `crewCalls` (`role`, `name`, `callTime`)
     - `castCalls` (`characterName`, `actorName`, `callTime`, optional `makeupTime`, `onSetTime`)
   - Cross-check that every character appearing in `sceneIds` has a corresponding entry in `castCalls`.

4. **Export Call Sheet (`export_call_sheet_markdown`)**
   - Call `export_call_sheet_markdown` for each `callSheetId` and save or present the formatted Markdown call sheet.
