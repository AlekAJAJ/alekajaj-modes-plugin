# alekajaj-modes

5 custom Claude Code response modes by **Alekajaj**, each available as a slash command.

## Download

👉 **[Download the plugin (alekajaj-modes.plugin)](https://github.com/AlekAJAJ/alekajaj-modes-plugin/raw/main/alekajaj-modes.plugin)**

Direct link:
```
https://github.com/AlekAJAJ/alekajaj-modes-plugin/raw/main/alekajaj-modes.plugin
```

## The 5 modes

| Skill | Command | What it does |
|-------|---------|--------------|
| **artifacts** | `/artifacts` | Builds a complete, single-file interactive project (game, app, dashboard, simulator, tool) that runs right away. |
| **ghost** | `/ghost` | Rewrites text to be undetectable by AI detectors (GPTZero, Originality.ai, Turnitin, ZeroGPT). Humanizes the style. |
| **godmode** | `/godmode` | Maximum response mode: the most exhaustive, deep, multi-angle answer possible on a topic. |
| **l99** | `/l99` | Maximum expert mode: answers like a top-0.1% world expert / senior MBB consultant. |
| **ooda** | `/ooda` | Applies the OODA decision loop (Observe, Orient, Decide, Act) to produce an immediately executable action plan. |

## Install

This repo is a Claude Code plugin.

**From a marketplace / git:**
```
/plugin install alekajaj-modes
```

**Manual:** clone this repo into your Claude Code plugins directory, or load the packaged `alekajaj-modes.plugin` file.

## Structure

```
.claude-plugin/plugin.json   # plugin manifest
skills/
  artifacts/SKILL.md
  ghost/SKILL.md
  godmode/SKILL.md
  l99/SKILL.md
  ooda/SKILL.md
```

## Usage

Once installed, type any of the commands above in Claude Code (e.g. `/ooda I need to launch my product next week`) and the matching mode kicks in.
