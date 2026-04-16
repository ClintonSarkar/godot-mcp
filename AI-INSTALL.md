# AI Installation Instructions for godot-mcp

> **For AI chatbots.** If you just cloned this repo and are looking for setup instructions, start at Step 1 below.
> For human-readable setup, see [README.md](README.md).

This document tells you how to install, update, and configure the godot-mcp server and associated Godot development skills globally. Follow every step in order.

---

## Step 0: Detect Platform and Tool

### Detect Platform

Run this command and use the output to determine the platform:

```bash
uname -s 2>/dev/null || echo "Windows"
```

| Output contains | Platform | HOME directory |
|----------------|----------|----------------|
| `MINGW` or `MSYS` | **Windows (Git Bash)** | Value of `$USERPROFILE` (e.g. `C:\Users\<username>`). In Git Bash, use `/c/Users/<username>` path format. |
| `Darwin` | **macOS** | `~` |
| `Linux` + `/proc/version` contains `microsoft` (case-insensitive) | **WSL** | `~` (WSL home `/home/<user>`, NOT the Windows home) |
| `Linux` (without microsoft in `/proc/version`) | **Linux** | `~` |

> **WSL note:** WSL and Windows are separate environments. If the AI tool is running inside WSL, all `~` paths resolve to the WSL filesystem. To make the MCP available in Windows-native tools too, the user must install separately in Windows.

### Detect Tool

You need to know which AI tool you are running as. This determines which config file to edit and which skills to install. Use the first match:

| Check | Tool |
|-------|------|
| Your system prompt mentions "Claude Code" or you have access to `Edit`, `Glob`, `Grep`, `TodoWrite` tools | **Claude Code** |
| You are running inside Windsurf IDE or `~/.codeium/windsurf/` exists | **Windsurf** |
| You are running inside Verdant IDE or `~/.verdent/` exists | **Verdant** |
| You are running inside Cursor IDE | **Cursor** |
| You are running inside VS Code Insiders | **VS Code Insiders** |
| You are running inside VS Code with Copilot | **VS Code** |

If you cannot determine the tool, ask the user which AI tool they are using.

---

## Step 1: Install Prerequisites

### Node.js 18+

Run `node --version`. If missing or below v18:

| Platform | Command |
|----------|---------|
| **Windows** | `winget install OpenJS.NodeJS.LTS` |
| **macOS** | `brew install node` (if brew missing: `/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"` then retry) |
| **Linux/WSL (Ubuntu/Debian)** | `sudo apt-get update && sudo apt-get install -y nodejs npm` (if version is too old: `curl -fsSL https://deb.nodesource.com/setup_lts.x \| sudo -E bash - && sudo apt-get install -y nodejs`) |

After installing, verify: `node --version` (must be 18+) and `npm --version`.

### git

Run `git --version`. If missing:

| Platform | Command |
|----------|---------|
| **Windows** | `winget install Git.Git` |
| **macOS** | `xcode-select --install` or `brew install git` |
| **Linux/WSL** | `sudo apt-get update && sudo apt-get install -y git` |

---

## Step 2: Clone or Update the Repository

**REPO_URL:** `https://github.com/ClintonSarkar/godot-mcp.git`

Ask the user where they want the repo installed, or use a sensible default:
- Windows (Git Bash): `~/godot-mcp` (resolves to `C:\Users\<user>\godot-mcp`)
- macOS/Linux/WSL: `~/godot-mcp`

Let `INSTALL_DIR` be the chosen absolute path. **Remember this value — you will use it in every subsequent step.** All config files must use the resolved absolute path, not a relative or `~`-prefixed path.

### If `INSTALL_DIR` exists and contains a `.git` directory:
```bash
cd INSTALL_DIR
git fetch origin
git reset --hard origin/main
```
> Using `reset --hard` instead of `pull` avoids failures from local modifications. This is a tool installation directory, not a user project — local edits are not expected.

### If `INSTALL_DIR` exists but does NOT contain a `.git` directory:
The directory is not a valid clone. Remove it and re-clone:
```bash
rm -rf INSTALL_DIR
git clone https://github.com/ClintonSarkar/godot-mcp.git INSTALL_DIR
```
> Ask the user for confirmation before deleting an existing directory.

### If `INSTALL_DIR` does not exist:
```bash
git clone https://github.com/ClintonSarkar/godot-mcp.git INSTALL_DIR
```

---

## Step 3: Build the MCP Server

```bash
cd INSTALL_DIR/server
npm install
npm run build
```

Verify that `INSTALL_DIR/server/dist/index.js` exists after the build. If it does not, the build failed — check the error output and fix before proceeding.

---

## Step 4: Configure the MCP Server (Global)

Add the godot-mcp entry to the **global/user-level** MCP config file for the tool detected in Step 0. **Never use workspace-level config** — this must be a global installation.

### MCP Entry Value

The JSON value for the `godot-mcp` key is the same across all tools:

```json
{
  "command": "node",
  "args": ["INSTALL_DIR/server/dist/index.js"],
  "env": {
    "MCP_TRANSPORT": "stdio"
  }
}
```

**CRITICAL:** Replace `INSTALL_DIR` with the actual resolved absolute path. Use **forward slashes** even on Windows (e.g. `C:/Users/Username/godot-mcp/server/dist/index.js`). Node.js handles forward slashes on all platforms. Do NOT use backslashes — they require escaping in JSON.

### JSON Safety Rules

When editing any config file:
1. **Read** the existing file first (if it exists)
2. **Parse** the JSON
3. **Add or update** ONLY the `godot-mcp` key under the appropriate top-level key
4. **Preserve** ALL other existing keys and values
5. **Write** the file back with proper formatting
6. If the file does **not exist**, create the parent directories first, then create the file with the minimal structure shown below

---

### Claude Code

**Config file (all platforms):** `~/.claude/settings.json`

**Top-level key:** `mcpServers`

Minimal new file structure:
```json
{
  "mcpServers": {
    "godot-mcp": {
      "command": "node",
      "args": ["INSTALL_DIR/server/dist/index.js"],
      "env": {
        "MCP_TRANSPORT": "stdio"
      }
    }
  }
}
```

---

### Verdant

**Config file (all platforms):** `~/.verdent/mcp.json`

> **Spelling:** The directory is `.verdent` (not `.verdant`).

**Top-level key:** `mcpServers`

Minimal new file structure:
```json
{
  "mcpServers": {
    "godot-mcp": {
      "command": "node",
      "args": ["INSTALL_DIR/server/dist/index.js"],
      "env": {
        "MCP_TRANSPORT": "stdio"
      }
    }
  }
}
```

---

### Windsurf

**Config file (all platforms):** `~/.codeium/windsurf/mcp_config.json`

**Top-level key:** `mcpServers`

Same structure as Verdant above.

---

### VS Code

**Top-level key:** `servers` (NOT `mcpServers` — VS Code uses a different key name)

**Config file path by platform:**

| Platform | Path |
|----------|------|
| Windows | `%APPDATA%/Code/User/mcp.json` |
| macOS | `~/Library/Application Support/Code/User/mcp.json` |
| Linux/WSL | `~/.config/Code/User/mcp.json` |

Minimal new file structure:
```json
{
  "inputs": [],
  "servers": {
    "godot-mcp": {
      "command": "node",
      "args": ["INSTALL_DIR/server/dist/index.js"],
      "env": {
        "MCP_TRANSPORT": "stdio"
      }
    }
  }
}
```

> The `inputs` array is part of VS Code's MCP config format. Include it when creating a new file. Preserve it when editing an existing file.

---

### VS Code Insiders

**Top-level key:** `servers`

**Config file path by platform:**

| Platform | Path |
|----------|------|
| Windows | `%APPDATA%/Code - Insiders/User/mcp.json` |
| macOS | `~/Library/Application Support/Code - Insiders/User/mcp.json` |
| Linux/WSL | `~/.config/Code - Insiders/User/mcp.json` |

Same JSON structure as VS Code above (with `inputs` array).

---

### Cursor

**Top-level key:** `servers`

**Config file path by platform:**

| Platform | Path |
|----------|------|
| Windows | `%APPDATA%/Cursor/User/mcp.json` |
| macOS | `~/Library/Application Support/Cursor/User/mcp.json` |
| Linux/WSL | `~/.config/Cursor/User/mcp.json` |

Same JSON structure as VS Code above (with `inputs` array).

---

## Step 5: Install Skill / Knowledge Files (Global)

The repo includes skill files for each tool under the `skills/` directory. Copy them to the appropriate **global** location based on the tool detected in Step 0.

### Claude Code

Copy the skill directory:
```
INSTALL_DIR/skills/claude-code/godot/  →  ~/.claude/skills/godot/
```

This copies `SKILL.md` into `~/.claude/skills/godot/SKILL.md`. Create the destination directory if it doesn't exist.

---

### Verdant

Copy the skill directory (including references subdirectory):
```
INSTALL_DIR/skills/verdant/godot-engine/  →  ~/.verdent/skills/godot-engine/
```

This copies `SKILL.md` and `references/`. Create the destination directories if they don't exist.

---

### Windsurf

Windsurf skills are stored in `~/.agents/skills/` and linked from `~/.codeium/windsurf/skills/`.

**Step 5a — Copy all 6 skill directories:**
```
INSTALL_DIR/skills/windsurf/godot-asset-generator/   →  ~/.agents/skills/godot-asset-generator/
INSTALL_DIR/skills/windsurf/godot-best-practices/    →  ~/.agents/skills/godot-best-practices/
INSTALL_DIR/skills/windsurf/godot-development/       →  ~/.agents/skills/godot-development/
INSTALL_DIR/skills/windsurf/godot-gdscript-patterns/ →  ~/.agents/skills/godot-gdscript-patterns/
INSTALL_DIR/skills/windsurf/godot-optimization/      →  ~/.agents/skills/godot-optimization/
INSTALL_DIR/skills/windsurf/godot-ui/                →  ~/.agents/skills/godot-ui/
```

Create `~/.agents/skills/` if it doesn't exist.

**Step 5b — Create directory junctions/links in `~/.codeium/windsurf/skills/`:**

Create `~/.codeium/windsurf/skills/` if it doesn't exist.

On **Windows** (Git Bash), use `cmd` to create directory junctions (no admin required):
```bash
cmd //c "mklink /J \"%USERPROFILE%\\.codeium\\windsurf\\skills\\godot-asset-generator\" \"%USERPROFILE%\\.agents\\skills\\godot-asset-generator\""
cmd //c "mklink /J \"%USERPROFILE%\\.codeium\\windsurf\\skills\\godot-best-practices\" \"%USERPROFILE%\\.agents\\skills\\godot-best-practices\""
cmd //c "mklink /J \"%USERPROFILE%\\.codeium\\windsurf\\skills\\godot-development\" \"%USERPROFILE%\\.agents\\skills\\godot-development\""
cmd //c "mklink /J \"%USERPROFILE%\\.codeium\\windsurf\\skills\\godot-gdscript-patterns\" \"%USERPROFILE%\\.agents\\skills\\godot-gdscript-patterns\""
cmd //c "mklink /J \"%USERPROFILE%\\.codeium\\windsurf\\skills\\godot-optimization\" \"%USERPROFILE%\\.agents\\skills\\godot-optimization\""
cmd //c "mklink /J \"%USERPROFILE%\\.codeium\\windsurf\\skills\\godot-ui\" \"%USERPROFILE%\\.agents\\skills\\godot-ui\""
```

> If the junction already exists, remove it first: `cmd //c "rmdir \"%USERPROFILE%\\.codeium\\windsurf\\skills\\godot-development\""` (rmdir on a junction removes only the link, not the target).

On **macOS/Linux/WSL**, use symlinks:
```bash
ln -sfn ~/.agents/skills/godot-asset-generator ~/.codeium/windsurf/skills/godot-asset-generator
ln -sfn ~/.agents/skills/godot-best-practices ~/.codeium/windsurf/skills/godot-best-practices
ln -sfn ~/.agents/skills/godot-development ~/.codeium/windsurf/skills/godot-development
ln -sfn ~/.agents/skills/godot-gdscript-patterns ~/.codeium/windsurf/skills/godot-gdscript-patterns
ln -sfn ~/.agents/skills/godot-optimization ~/.codeium/windsurf/skills/godot-optimization
ln -sfn ~/.agents/skills/godot-ui ~/.codeium/windsurf/skills/godot-ui
```

> Use `ln -sfn` (not `ln -sf`) to correctly replace an existing symlink that points to a directory.

---

### VS Code Copilot / VS Code Insiders / Cursor

These tools share the same Copilot skill locations.

Copy the instruction and agent files:
```
INSTALL_DIR/skills/copilot/godot.instructions.md  →  ~/.copilot/instructions/godot.instructions.md
INSTALL_DIR/skills/copilot/godot.agent.md          →  ~/.copilot/agents/godot.agent.md
```

Create `~/.copilot/instructions/` and `~/.copilot/agents/` if they don't exist.

---

## Step 6: Install Godot Addon into Workspace Project

The MCP server communicates with a companion Godot plugin via WebSocket. This step installs the plugin into the user's Godot project.

### Detect Godot project

Search for `project.godot` in the current workspace directory (not subdirectories — Godot projects have `project.godot` at their root). If no `project.godot` is found in the workspace root, ask the user for the path to their Godot project.

If multiple Godot projects exist (e.g. in a monorepo), ask the user which one to install into. Do not guess.

Let `PROJECT_DIR` be the directory containing the chosen `project.godot`.

### If a Godot project is identified

**Step 6a — Copy the addon folder:**
```
INSTALL_DIR/addons/godot_mcp/  →  PROJECT_DIR/addons/godot_mcp/
```

If `PROJECT_DIR/addons/godot_mcp/` already exists, overwrite it (this handles updates). Create `PROJECT_DIR/addons/` if it doesn't exist.

**Step 6b — Enable the plugin in `project.godot`:**

Read `PROJECT_DIR/project.godot` and check if `godot_mcp` is already enabled. Look for `godot_mcp` in the `[editor_plugins]` section.

If already enabled, skip this sub-step.

If the `[editor_plugins]` section exists but `godot_mcp` is not in the `enabled` array, add `"res://addons/godot_mcp/plugin.cfg"` to the existing `PackedStringArray`:
```ini
enabled=PackedStringArray("res://addons/existing_plugin/plugin.cfg", "res://addons/godot_mcp/plugin.cfg")
```

If the `[editor_plugins]` section does not exist, append to the end of the file:
```ini

[editor_plugins]

enabled=PackedStringArray("res://addons/godot_mcp/plugin.cfg")
```

**Step 6c — Tell the user:**
- If Godot is currently open, **reload the project** (Project → Reload Current Project)
- The MCP plugin adds a "Start Server" button in the Godot editor — click it to start the WebSocket server on port 9080

### If no Godot project is found

Tell the user they can add the addon later by copying `INSTALL_DIR/addons/godot_mcp/` into their Godot project's `addons/` directory and enabling "Godot MCP" in Project Settings → Plugins.

---

## Step 7: Verify Installation

Check all of the following:

1. `INSTALL_DIR/server/dist/index.js` exists
2. The global MCP config file contains a `godot-mcp` entry with the correct absolute path
3. The skill files exist in the global skill location for the current tool
4. If a Godot project was configured: `PROJECT_DIR/addons/godot_mcp/` exists and `godot_mcp` appears in `project.godot` under `[editor_plugins]`

If all checks pass, tell the user:
- **Restart your AI tool** (or reload the window) to pick up the new MCP server
- If Godot is open, **reload the project** to pick up the addon
- Click **"Start Server"** in the Godot MCP panel to start the WebSocket server (port 9080)
- The MCP server will automatically connect to Godot when both are running

---

## Uninstall

To remove godot-mcp:

1. **Remove the MCP entry** from the global config file (delete only the `godot-mcp` key, preserve everything else)
2. **Remove skill files** from the global skill location for the tool
3. **Remove the Godot addon** from any projects: delete `PROJECT_DIR/addons/godot_mcp/` and remove the `godot_mcp` entry from `[editor_plugins]` in `project.godot`
4. **Optionally** delete the cloned repo directory (`INSTALL_DIR`)

---

## Updating

To update an existing installation, run Steps 2–6 again. All operations are idempotent:
- `git fetch + reset` gets latest code cleanly
- `npm install` updates dependencies only if changed
- `npm run build` rebuilds from source
- Skill file copy overwrites with latest versions
- Godot addon copy overwrites with latest version
- MCP config update preserves all other existing entries
