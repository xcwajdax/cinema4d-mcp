# Changelog

All notable changes to **cinema4d-mcp** are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added

- **Business-card editing commands** — six new socket commands that let
  an LLM (or any MCP client) edit a typical "wizytowka" scene without
  hand-rolling `execute_python` boilerplate. All are atomic: a single
  `StartUndo` / `EndUndo` per call so the user can roll back the whole
  edit in one Ctrl+Z.
  - `set_text(object_name, text)` — set the string content of a
    single MoGraph Text (type 1019268).
  - `set_texts(updates=[{name, text}, ...])` — batch-update several
    MoGraph Text objects in one atomic Undo group.
  - `get_text(object_name)` — read the current string.
  - `list_texts()` — return `name -> text` for every MoGraph Text in
    the active document.
  - `set_bitmap(object_name?, png_path)` — set `BITMAPSHADER_FILENAME`
    on a Shader Effector's inner Bitmap Shader. `object_name` is
    optional; if omitted, the first Shader Effector containing a
    Bitmap Shader is used.
  - `update_business_card(png_path?, texts?)` — one-shot: set the QR
    bitmap and update any number of texts in a single call.
- `CHANGELOG.md`, `ROADMAP.md`, `CONTRIBUTING.md` — project documentation.
- GitHub issue templates (`bug_report.md`, `feature_request.md`).
- Expanded `README.md` troubleshooting section with the splash-screen
  workaround and `execute_python` sandbox limits.

### Fixed

- **`load_scene` three critical bugs on Cinema 4D R2025+`**:
  - `args=file_path` unpacked the path string char-by-char into positional
    arguments, causing `takes 1 positional argument but N were given` for any
    path longer than one character. Wrapped in `args=(file_path,)`.
  - `LoadDocument(file_path, c4d.SCENEFILTER_NONE)` returned a document with
    `GetFirstObject() == None` — scenes appeared empty after load. Switched
    to `c4d.SCENEFILTER_OBJECTS`.
  - `InsertBaseDocument(new_doc)` was a duplicate insert that crashed C4D on
    the second `load_scene` call in a session. Removed.

## [0.1.0] — 2025-04-30

### Changed

- Plugin updates for Cinema 4D R2025 compatibility, context-awareness and
  improved object search logic.

## [0.0.x] — 2024 to early 2025

Initial releases. Socket-based plugin (`mcp_server_plugin.pyp`) speaking
JSON over TCP (`127.0.0.1:5555`) plus the stdio MCP server (`main.py`).
Commands: `get_scene_info`, `list_objects`, `load_scene`, `save_scene`,
`execute_python`, `group_objects`, `render_frame`, `render_preview`,
`snapshot_scene`, `export_obj`, `create_camera`, `set_keyframe`,
`get_object_properties`.

[Unreleased]: https://github.com/xcwajdax/cinema4d-mcp/compare/MLdataGEN...fix/c4d2025-bugs
[0.1.0]: https://github.com/xcwajdax/cinema4d-mcp/releases/tag/v0.1.0
