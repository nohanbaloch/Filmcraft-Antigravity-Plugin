# Artcraft FilmCraft Antigravity Plugin

Self-contained Antigravity plugin bundle for **Artcraft FilmCraft**, covering screenwriting, film pre-production, and previs/video editing workflows with `filmcraft-editor`. It pairs a TypeScript MCP server (`server/`) with 8 specialized workflow skills (`skills/`).

## Repository Structure

```text
Filmcraft-plugin/
├── assets/
│   └── logo.svg                 # Plugin icon
├── mcp_config.json              # MCP server launch configuration (node server/build/index.js)
├── plugin.json                  # Antigravity plugin manifest and suggested prompts
├── server/                      # TypeScript MCP server (filmcraft-mcp)
│   ├── package.json
│   ├── tsconfig.json
│   └── src/
│       ├── index.ts             # Stdio MCP entrypoint
│       ├── server.ts            # Tool, resource, and prompt registrations
│       ├── store.ts             # JSON project persistence
│       ├── fountain.ts          # Fountain screenplay parser and exporter
│       ├── formatters.ts        # Storyboard, stripboard, and call sheet formatters
│       ├── types.ts             # Domain types
│       └── test/
│           └── filmcraft.test.ts
└── skills/                      # 8 Antigravity workflow skills
    ├── filmcraft-story-bible/
    ├── filmcraft-fountain-writer/
    ├── filmcraft-shot-director/
    ├── filmcraft-storyboard-artist/
    ├── filmcraft-line-producer/
    ├── filmcraft-pipeline/
    ├── filmcraft-previs-handoff/
    └── filmcraft-gaming-editor/
```

## Prerequisites

- Node.js 22+ (with `npm`)
- Antigravity IDE / CLI

## Installation

1. Build the bundled MCP server inside `server/`:

   ```bash
   cd server
   npm ci && npm run build
   ```

2. Copy or symlink this repository directory into `~/.gemini/config/plugins/filmcraft/`:

   - **macOS / Linux**:
     ```bash
     ln -s /path/to/Filmcraft-plugin ~/.gemini/config/plugins/filmcraft
     ```
   - **Windows (PowerShell)**:
     ```powershell
     New-Item -ItemType SymbolicLink -Path "$env:USERPROFILE\.gemini\config\plugins\filmcraft" -Target "C:\path\to\Filmcraft-plugin"
     ```

3. Avoid duplicate MCP server registrations:
   - If `filmcraft` is already configured in `~/.gemini/config/mcp_config.json`, remove it from there or omit `mcp_config.json` from the plugin directory.

4. (Optional) Configure a fixed project data directory in `mcp_config.json`:

   ```json
   {
     "mcpServers": {
       "filmcraft": {
         "command": "node",
         "args": ["server/build/index.js"],
         "env": {
           "FILMCRAFT_DATA_DIR": "/absolute/path/to/filmcraft-projects"
         }
       }
     }
   }
   ```

## Workflow Skills

| Skill | Purpose |
| :--- | :--- |
| `filmcraft-story-bible` | Initialize a project (`create_project`) and build its story bible: logline, characters (`upsert_character`), and filming locations (`upsert_location`). |
| `filmcraft-fountain-writer` | Draft, revise, import (`parse_fountain_script`), and export (`export_fountain_script`) Fountain-formatted screenplays. |
| `filmcraft-shot-director` | Break down scenes into coverage-complete camera shot lists (`add_shot`, `update_shot`, `get_shot_list`) with framing, angles, movement, lenses, and runtime budgeting. |
| `filmcraft-storyboard-artist` | Generate structured storyboard prompts (`generate_storyboard_prompts`) from shot lists and optionally render storyboard frames with image generation. |
| `filmcraft-line-producer` | Group scenes into shooting stripboards (`export_stripboard`) and generate daily production call sheets (`create_call_sheet`, `export_call_sheet_markdown`). |
| `filmcraft-pipeline` | Orchestrate the full pre-production workflow end-to-end from concept and story bible through screenplay, shot lists, storyboards, stripboard, and call sheets with phase checkpoints. |
| `filmcraft-previs-handoff` | Bridge Filmcraft shot lists and storyboard prompts into `filmcraft-editor` timelines (animatics) or `blender` scenes (3D blocking). |
| `filmcraft-gaming-editor` | Structure and edit gaming YouTube videos using retention pacing, beat sheets, sound design, and `filmcraft-editor` timeline tools. |

## MCP Server Reference (`filmcraft-mcp`)

The bundled MCP server (`server/build/index.js`) communicates over stdio and exposes 15 tools, 1 resource template, and 1 prompt.

### Project & Story Bible Tools

- `create_project` — Create a new project (`title`, `logline`, `genre`, `format` [`feature` | `short` | `series_episode` | `commercial` | `documentary`], `aspectRatio`, `targetRuntimeMinutes`, optional `projectId`, `dataDir`).
- `list_projects` — List all projects in the active data directory.
- `get_project_summary` — Return production statistics, characters, locations, scenes, and call sheets for a project.
- `upsert_character` — Add or update a character in a project.
- `upsert_location` — Add or update a filming location in a project.

### Screenplay & Fountain Tools

- `upsert_scene` — Add or update a scene with slugline, Fountain script content, breakdown elements, and 1/8th page count.
- `parse_fountain_script` — Parse Fountain-formatted screenplay text into structured scenes, locations, and speaking characters, and import them into a project.
- `export_fountain_script` — Export a project's scenes as a `.fountain` screenplay document.

### Cinematography & Storyboard Tools

- `add_shot` — Add a camera shot to a scene's shot list.
- `update_shot` — Update a shot's status, framing, lens, or notes.
- `get_shot_list` — Retrieve the shot list for a specific scene or the entire project.
- `generate_storyboard_prompts` — Generate structured visual storyboard prompts (composition, lens, angle, lighting, action) from project shots.

### Scheduling & Production Tools

- `export_stripboard` — Group scenes by `INT`/`EXT`, time of day, and location to generate a shooting stripboard.
- `create_call_sheet` — Create or update a production call sheet for a shoot day.
- `export_call_sheet_markdown` — Export a formatted production call sheet in Markdown.

### Resources & Prompts

- Resource `project-json` (`filmcraft://project/{projectId}`) — Full JSON state of a Filmcraft pre-production project.
- Prompt `screenplay_scene_writer` — Draft a Fountain-formatted screenplay scene ready for import with `parse_fountain_script`.

## Data Storage

Each project is persisted as a JSON file named `<projectId>.json`. The storage directory is resolved in the following order:

1. Per-call `dataDir` tool parameter (if provided)
2. `FILMCRAFT_DATA_DIR` environment variable (if set)
3. `.filmcraft/` in the current working directory

## Example Prompts

- *"Create a new short film project in Filmcraft and set up its story bible"*
- *"Draft a Fountain scene and break it down into a camera shot list"*
- *"Generate a shooting stripboard and Day 1 call sheet for my Filmcraft project"*
- *"Run the full Filmcraft pre-production pipeline for a 5-minute sci-fi short"*

## Development & Testing

All server source code and tests live in `server/`:

```bash
cd server
npm run build   # Compile TypeScript to server/build/
npm test        # Compile and run Node test suite (build/test/*.test.js)
npm start       # Run the compiled MCP server over stdio
```
