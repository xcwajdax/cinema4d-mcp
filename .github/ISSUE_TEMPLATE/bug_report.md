---
name: Bug report
about: Something in the plugin, the MCP server, or the install steps is broken
title: "[bug] "
labels: bug
assignees: xcwajdax
---

## What happened

A short, factual description of the symptom. One or two sentences.

## What I expected

What you expected to happen instead.

## Reproduction

Step-by-step. The shorter the better. If the bug only fires on a
specific scene, attach a minimal `.c4d` (or describe the object types
involved — Cloner, GridArray, Shader Effector, etc.).

## Environment

- Cinema 4D version: (e.g. 2025.3.3 — visible in `Help > About`)
- OS: (Windows 11 / macOS 14 / Linux)
- MCP client: (Claude Desktop, Claude Code, Hermes, custom)
- Plugin version / commit: (`git rev-parse HEAD` in this repo)
- MCP server version: (`pip show cinema4d-mcp`)

## Logs

The single most useful thing is the full line from the C4D console
after a failing command. Copy-paste, do not paraphrase.

```
[C4D PYTHON] Starting script execution
... (full error traceback) ...
[C4D PYTHON] Script execution completed
```

## Workaround

If you found one, share it here.
