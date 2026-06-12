# Roadmap

Long-form direction for the **cinema4d-mcp** project. This is a working
document — sections move as work lands. If you want to take on one of
these, open an issue first so we can talk about API and test plan.

---

## Vision

A small, fast, well-tested bridge between an MCP-compatible LLM client
(Claude Desktop, Claude Code, Hermes, anything that speaks stdio MCP) and
a running Cinema 4D session. The plugin should expose enough commands to
build and inspect a scene end-to-end without the user ever leaving the
chat window.

The 0.1.x series targets R2024+; the next major (0.2.x) will tighten
C4D 2025+ API behavior and lock in transport stability.

---

## Now (Q3 2026)

### C4D 2025 stability

- [x] `load_scene` three-bug patch landed on `fix/c4d2025-bugs`.
- [ ] Verify `save_scene` doesn't lose `SetActiveDocument` reference after
      second call (current behavior: `get_scene_info` returns
      `NoneType GetDocumentName` until C4D is restarted).
- [ ] Move `execute_python` 15s timeout into the plugin (currently the
      wrapper does it via regex on function name — fragile).
- [ ] Add a `plugin_info` command reporting C4D version, plugin version,
      scene count, socket port.

### Documentation

- [x] CHANGELOG, ROADMAP, CONTRIBUTING, GitHub issue templates.
- [ ] Architecture diagram (plugin ↔ MCP server ↔ LLM client).
- [ ] End-to-end example: build a 3×3 cube grid from a chat prompt.
- [ ] Recorded screencast of the QR-code-from-PNG workflow.

### Testing

- [ ] CI that boots a headless C4D via `Commandline.exe` and runs a
      fixed scenario against the socket (skipped in forks without
      Maxon activation).
- [ ] Property-based tests on JSON protocol round-trips.

---

## Next (Q4 2026)

### MoGraph 2 support

- [ ] `GridArray` object (C4D 2025 motion generator) commands:
      `create_grid_array`, `set_grid_array_size`.
- [ ] Bake via `SendModelingCommand(MCOMMAND_CURRENTSTATETOOBJECT, ...)`
      helper exposed as `bake_to_object` command.
- [ ] Built-in Mesh Extractors: every Cloner mode → real geometry in one
      step, no Python on the LLM side.

### Manual OBJ / STL export

- [ ] `export_obj` working on R2025+ (built-in C4D OBJ exporter is broken).
      See `qr-c4d-agent` reference pipeline.
- [ ] `export_stl` binary writer (similar to OBJ but smaller + closed).
- [ ] Auto-Welded boolean unions for adjacent cube modules — useful for
      printable QR codes where each module is a 1-bit cube.

### Transport

- [ ] Native MCP-over-stdio transport alongside the existing JSON-over-TCP
      socket, so the plugin can be wrapped by the MCP server without the
      socket step.
- [ ] Optional Unix domain socket on macOS/Linux for lower latency.
- [ ] Optional TLS on the TCP socket for remote (non-localhost) setups.

---

## Later (2027+)

### Bigger C4D scenes

- [ ] Chunked mesh export for scenes with >1M polygons (the 15s Python
      sandbox makes single-shot export impractical).
- [ ] Streaming geometry reads over the socket so the MCP client can
      process faces in parallel.

### Render / preview

- [ ] `render_quick` is already shipped (R2024+); expand to support
      render-to-base64 chunks for chat-side previews.
- [ ] Material / texture introspection commands.

### Smart linking

- [ ] GUID-based object reference (already partially in 0.1.x) so an LLM
      can say "the cube I just created" without re-querying.
- [ ] Undo/redo wrappers so a multi-step script can be rolled back
      atomically.

---

## Out of scope

- **Real-time viewport streaming.** Use a remote-desktop / streaming app.
- **Asset management.** Cinema 4D's asset browser is rich — the LLM
  shouldn't own it.
- **Non-Cinema-4D DCCs.** A blender-mcp, houdini-mcp, etc. would be
  separate projects.

---

## How to influence this list

Open an issue with the `proposal` label. Include:

- One-sentence problem statement.
- Which commands / data you'd want to see.
- A reference scene or workflow it would unlock.
- Whether you'd want to write the PR yourself.
