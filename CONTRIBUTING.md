# Contributing

Thanks for wanting to make **cinema4d-mcp** better. Cinema 4D plugin
development is a small world; your bug reports, PRs and ideas are how
this thing moves forward.

## Ground rules

1. **Open an issue first for non-trivial changes.** API surface in
   `server.py` and `mcp_server_plugin.pyp` is meant to stay stable. If
   your change would break a command signature, let's talk before you
   spend the afternoon on it.
2. **One logical change per commit.** Easier to review, easier to
   revert, easier to blame.
3. **No drive-by formatting.** Don't run black / prettier over the
   whole tree in a "fix" PR. Touch only what you're actually changing.
4. **C4D is not a UNIX process.** Commands in the plugin run on
   C4D's main thread via `SpecialEventAdd`. Don't assume blocking
   semantics. Don't fork the process. Don't `import os` — the
   `execute_python` sandbox bans it.

## Development setup

You need:

- A Cinema 4D R2024+ install (R2025+ recommended — that's where the
  fixes target).
- Python 3.10+.
- A copy of this repository in a path you'll remember.

### Loading the plugin

The plugin is a `.pyp` file (compiled-from-source Python) and lives at
`c4d_plugin/mcp_server_plugin.pyp`. To load it:

1. Copy or symlink it into your user plugin folder. On Windows that's
   `%APPDATA%\Maxon\Maxon Cinema 4D <version>_<hash>\plugins\`.
2. Restart Cinema 4D.
3. Watch the C4D console for a line like
   `mcp_server_plugin with module <something>`. If you don't see it,
   the plugin didn't load — check Python version compatibility and
   that the `.pyp` file isn't being shadowed by a stale
   `__pycache__/mcp_server_plugin.cpython-*.pyc`.

### Plugin reload loop

The plugin does **not** hot-reload. To pick up code changes you have
to restart Cinema 4D. That makes for slow iteration. Two tips:

- Delete `__pycache__/mcp_server_plugin.cpython-*.pyc` after each
  patch. C4D's bytecode cache can otherwise serve an older module
  on next launch and your fix won't seem to land.
- If you only need to test a code path in `execute_python`, do that
  end-to-end with `c4d.documents.LoadDocument(...)` and
  `SendModelingCommand(...)` inside the call — the wrapper has a 15s
  timeout but most single-shot operations fit.

### Smoke-test command sequence

After each restart, verify the socket is alive before doing anything
else:

```python
# In a Python REPL, or via the test harness in tests/
import socket, json
s = socket.create_connection(("127.0.0.1", 5555), timeout=3)
s.sendall((json.dumps({"command": "get_scene_info"}) + "\n").encode())
print(s.recv(4096).decode())
```

If that hangs, the most common cause is the C4D splash screen
blocking the plugin from loading — see the **Troubleshooting**
section in the README for the workaround.

## Where to put new code

| Layer | File | Responsibility |
| --- | --- | --- |
| MCP protocol | `main.py`, `src/cinema4d_mcp/server.py` | Talk to the LLM client. Validate inputs. |
| Transport | `src/cinema4d_mcp/utils.py`, socket plumbing | JSON over TCP, framing, timeouts. |
| C4D actions | `c4d_plugin/mcp_server_plugin.pyp` | Run the actual scene work. Keep this layer thin — most of the logic should live on the server side, not inside C4D's Python. |

## C4D 2025+ API quirks

Stuff we have tripped on; saving you the same afternoon:

- **`SendModelingCommand` arg 4 is `BaseContainer`, not `doc`.** Doc is
  arg 5. Easy to flip.
- **`LoadDocument` with `SCENEFILTER_NONE` returns an empty document.**
  Use `SCENEFILTER_OBJECTS`.
- **Generators (Cloner, GridArray, Plain Effector) have no geometry
  without cache.** Call `obj.GetCache() or obj.GetDeformCache()` before
  reading `GetAllPoints()`.
- **MoGraph 2 removed Cloner Grid mode.** The new `MGCLONER_MODE` values
  are `Cluster / Iterate / Random / Blend / Sort`. For an N×N grid in
  R2025 use the `GridArray` motion generator, not Cloner.
- **`hasattr(c4d, "FOO")` raises `AttributeError`**, not returns `False`,
  for missing module-level attributes. Use `try / except AttributeError`.
- **`c4d.documents.GetDocuments()` does not exist** in the Python SDK.
  Iterate via `GetFirstDocument` / `GetNextDocument`, or hold a reference
  returned by `LoadDocument`.

## Pull request checklist

- [ ] Diff is focused and reviewable in < 5 minutes.
- [ ] At least one real C4D run exercised the change.
- [ ] `CHANGELOG.md` updated under the `[Unreleased]` heading.
- [ ] Commit message uses Conventional Commits
      (`feat:`, `fix:`, `chore:`, `docs:`, `refactor:`, `test:`).
- [ ] No accidental drive-by formatting.

## Reporting bugs

Use the **Bug report** issue template. The most useful things you can
include are the full line from the C4D console
(`[C4D PYTHON] ...`) and the exact command you sent.

## Code of conduct

Be kind. We've all broken C4D at 2am.
