# Cinema4D MCP — Model Context Protocol (MCP) Server

Cinema4D MCP Server connects Cinema 4D to Claude, enabling prompt-assisted 3D manipulation.

## Table of Contents

- [Components](#components)
- [Prerequisites](#prerequisites)
- [Installation](#installation)
- [Setup](#setup)
- [Usage](#usage)
- [Development](#development)
- [Troubleshooting & Debugging](#troubleshooting--debugging)
- [File Structure](#file-structure)
- [Tool Commands](#tool-commands)

## Components

1. **C4D Plugin**: A socket server that listens for commands from the MCP server and executes them in the Cinema 4D environment.
2. **MCP Server**: A Python server that implements the MCP protocol and provides tools for Cinema 4D integration.

## Prerequisites

- Cinema 4D (R2024+ recommended)
- Python 3.10 or higher (for the MCP Server component)

## Installation

To install the project, follow these steps:

### Clone the Repository

```bash
git clone https://github.com/ttiimmaacc/cinema4d-mcp.git
cd cinema4d-mcp
```

### Install the MCP Server Package

```bash
pip install -e .
```

### Make the Wrapper Script Executable

```bash
chmod +x bin/cinema4d-mcp-wrapper
```

## Setup

### Cinema 4D Plugin Setup

To set up the Cinema 4D plugin, follow these steps:

1. **Copy the Plugin File**: Copy the `c4d_plugin/mcp_server_plugin.pyp` file to Cinema 4D's plugin folder. The path varies depending on your operating system:

   - macOS: `/Users/USERNAME/Library/Preferences/Maxon/Maxon Cinema 4D/plugins/`
   - Windows: `C:\Users\USERNAME\AppData\Roaming\Maxon\Maxon Cinema 4D\plugins\`

2. **Start the Socket Server**:
   - Open Cinema 4D.
   - Go to Extensions > Socket Server Plugin
   - You should see a Socket Server Control dialog window. Click Start Server.

### Claude Desktop Configuration

To configure Claude Desktop, you need to modify its configuration file:

1. **Open the Configuration File**:

   - macOS: `~/Library/Application Support/Claude/claude_desktop_config.json`
   - Windows: `%APPDATA%\Claude\claude_desktop_config.json`
   - Alternatively, use the Settings menu in Claude Desktop (Settings > Developer > Edit Config).

2. **Add MCP Server Configuration**:
   For development/unpublished server, add the following configuration:
   ```json
   "mcpServers": {
     "cinema4d": {
       "command": "python3",
       "args": ["/Users/username/cinema4d-mcp/main.py"]
     }
   }
   ```
3. **Restart Claude Desktop** after updating the configuration file.
<details>

  <summary>[TODO] For published server</summary>

```json
{
  "mcpServers": {
    "cinema4d": {
      "command": "cinema4d-mcp-wrapper",
      "args": []
    }
  }
}
```

   </details>

## Usage

1. Ensure the Cinema 4D Socket Server is running.
2. Open Claude Desktop and look for the hammer icon 🔨 in the input box, indicating MCP tools are available.
3. Use the available [Tool Commands](#tool-commands) to interact with Cinema 4D through Claude.

## Testing

### Command Line Testing

To test the Cinema 4D socket server directly from the command line:

```bash
python main.py
```

You should see output confirming the server's successful start and connection to Cinema 4D.

### Testing with MCP Test Harness

The repository includes a simple test harness for running predefined command sequences:

1. **Test Command File** (`tests/mcp_test_harness.jsonl`): Contains a sequence of commands in JSONL format that can be executed in order. Each line represents a single MCP command with its parameters.

2. **GUI Test Runner** (`tests/mcp_test_harness_gui.py`): A simple Tkinter GUI for running the test commands:

   ```bash
   python tests/mcp_test_harness_gui.py
   ```

   The GUI allows you to:

   - Select a JSONL test file
   - Run the commands in sequence
   - View the responses from Cinema 4D

This test harness is particularly useful for:

- Rapidly testing new commands
- Verifying plugin functionality after updates
- Recreating complex scenes for debugging
- Testing compatibility across different Cinema 4D versions

## Troubleshooting & Debugging

1. Check the log files:

   ```bash
   tail -f ~/Library/Logs/Claude/mcp*.log
   ```

2. Verify Cinema 4D shows connections in its console after you open Claude Desktop.

3. Test the wrapper script directly:

   ```bash
   cinema4d-mcp-wrapper
   ```

4. If there are errors finding the mcp module, install it system-wide:

   ```bash
   pip install mcp
   ```

5. For advanced debugging, use the [MCP Inspector](https://github.com/modelcontextprotocol/inspector):
   ```bash
   npx @modelcontextprotocol/inspector uv --directory /Users/username/cinema4d-mcp run cinema4d-mcp
   ```

### Cinema 4D 2025+ known issues

#### Plugin never loads / socket port 5555 is not listening

**Symptom:** `Cinema 4D` process is running, but the MCP socket
(`127.0.0.1:5555`) refuses connections. Restarting C4D does not help.

**Cause:** The Cinema 4D start page / welcome screen / "Open Recent"
modal blocks the Python plugin from loading. The plugin only finishes
init once that modal is dismissed.

**Fix:**
1. Open Cinema 4D manually once.
2. `Edit > Preferences > Interface` (or `Program > Preferences` on macOS).
3. Uncheck **"Open Start Page on Launch"** (name may vary: "Show
   Welcome Screen", "Show Splash Screen", "Open Recent on Launch").
4. Save the preferences and restart Cinema 4D.

The plugin will now load and the socket will be open before the
welcome screen would normally appear.

#### `load_scene` returns success but the scene is empty

**Fixed in the latest commit on `fix/c4d2025-bugs`.** Earlier
versions used `c4d.SCENEFILTER_NONE`, which loads the document but
strips every object from it. After upgrading, scenes load with all
geometry, materials and tags intact.

#### "takes 1 positional argument but N were given" on `load_scene`

**Fixed.** The wrapper was passing the path string as a positional
arg, which Python unpacked char-by-char. The fix wraps the path in
a one-element tuple: `args=(file_path,)`.

#### `execute_python` returns "Banned keyword found in code: import os"

The plugin's `execute_python` command runs user code in a restricted
sandbox. `import os` is blocked.

**Workaround:** Use `c4d.storage` for filesystem checks, or do the
file-existence check in the host Python and pass the result in as a
string variable.

#### `execute_python` returns "Execution on main thread timed out after 15s"

The plugin enforces a 15-second timeout on user Python. Cancellable
in the wrapper by naming your function anything that does **not**
contain the word `execute` (the wrapper's regex `if "execute" in
func.__name__` opts a function into the timeout).

**Workaround:** Move the long-running work to a script file on disk
and shell out from inside the timed function, or split into multiple
shorter `execute_python` calls.

#### `get_scene_info` returns `NoneType GetDocumentName` after `save_scene`

**Known issue, partial fix in 0.1.x.** Calling `save_scene` can lose
the active-document reference, after which `get_scene_info` and
`list_objects` return `NoneType` errors until Cinema 4D is restarted.
Workaround: drive everything through a single `execute_python` call —
it sets the active document explicitly via
`c4d.documents.SetActiveDocument(...)`.

#### Generators return no geometry

`Cloner`, `GridArray`, `Plain Effector` and other MoGraph objects
return empty `GetAllPoints()` until the cache is built. Always read
geometry from `obj.GetCache() or obj.GetDeformCache()` rather than
the object itself.

```python
mesh = obj.GetObject()  # or op.GetDown()
cache = mesh.GetCache() or mesh.GetDeformCache()
if cache is None:
    # nothing baked yet
    return
pts = cache.GetAllPoints()
polys = cache.GetAllPolygons()
```

#### Cloner Grid mode disappeared in C4D 2025

`MGCLONER_MODE` no longer has a "Grid" value in MoGraph 2. The valid
modes are `Cluster`, `Iterate`, `Random`, `Blend`, `Sort`. For an
N×N grid of clones in R2025+, use the separate `GridArray` motion
generator.

## Project File Structure

```
cinema4d-mcp/
├── .gitignore
├── LICENSE
├── README.md
├── main.py
├── pyproject.toml
├── setup.py
├── bin/
│   └── cinema4d-mcp-wrapper
├── c4d_plugin/
│   └── mcp_server_plugin.pyp
├── src/
│   └── cinema4d_mcp/
│       ├── __init__.py
│       ├── server.py
│       ├── config.py
│       └── utils.py
└── tests/
    ├── test_server.py
    ├── mcp_test_harness.jsonl
    └── mcp_test_harness_gui.py
```

## Tool Commands

### General Scene & Execution

- `get_scene_info`: Get summary info about the active Cinema 4D scene. ✅
- `list_objects`: List all scene objects (with hierarchy). ✅
- `group_objects`: Group selected objects under a new null. ✅
- `execute_python`: Execute custom Python code inside Cinema 4D. ✅
- `save_scene`: Save the current Cinema 4D project to disk. ✅
- `load_scene`: Load a `.c4d` file into the scene. ✅
- `set_keyframe`: Set a keyframe on an objects property (position, rotation, etc.). ✅

### Object Creation & Modification

- `add_primitive`: Add a primitive (cube, sphere, cone, etc.) to the scene. ✅
- `modify_object`: Modify transform or attributes of an existing object. ✅
- `create_abstract_shape`: Create an organic, non-standard abstract form. ✅

### Cameras & Animation

- `create_camera`: Add a new camera to the scene. ✅
- `animate_camera`: Animate a camera along a path (linear or spline-based). ✅

### Lighting & Materials

- `create_light`: Add a light (omni, spot, etc.) to the scene. ✅
- `create_material`: Create a standard Cinema 4D material. ✅
- `apply_material`: Apply a material to a target object. ✅
- `apply_shader`: Generate and apply a stylized or procedural shader. ✅

### Redshift Support

- `validate_redshift_materials`: Check Redshift material setup and connections. ✅ ⚠️ (Redshift materials not fully implemented)

### MoGraph & Fields

- `create_mograph_cloner`: Add a MoGraph Cloner (linear, radial, grid, etc.). ✅
- `add_effector`: Add a MoGraph Effector (Random, Plain, etc.). ✅
- `apply_mograph_fields`: Add and link a MoGraph Field to objects. ✅

### Business-card editing

For scenes that combine MoGraph Text (type 1019268) objects with a
Shader Effector wrapping a Bitmap Shader — the typical "wizytowka"
template — these commands let an LLM swap the QR bitmap and rewrite
all of the contact text in one call, atomically, with a single Undo
group.

- `list_texts`: Return `{name: text}` for every MoGraph Text in the active document. ✅
- `get_text(object_name)`: Read the string content of a single MoGraph Text. ✅
- `set_text(object_name, text)`: Set the string content of a single MoGraph Text. ✅
- `set_texts(updates=[{name, text}, ...])`: Batch-update several MoGraph Text objects in one atomic Undo group. ✅
- `set_bitmap(object_name?, png_path)`: Set `BITMAPSHADER_FILENAME` on a Shader Effector's inner Bitmap Shader. `object_name` defaults to the first Shader Effector with a Bitmap Shader. ✅
- `update_business_card(png_path?, texts?)`: One-shot: set the QR bitmap and update any number of texts, all in a single Undo group. ✅

The `texts` dict uses the MoGraph Text object name as key
(`TYTUL`, `TEL`, `ADRESWWW`, etc.) and the new string as value. Example
atomic one-shot edit:

```json
{
  "command": "update_business_card",
  "png_path": "C:/qr/new_qr.png",
  "texts": {
    "TYTUL": "TOPKEK
\n",
    "TEL": "+48 784 997 575",
    "ADRESWWW": "www.topkek.info"
  }
}
```

The LLM can build this same call from a single prompt like "set the
phone to +48 100 200 300" by first calling `list_texts` to discover
the current text object names, then sending `update_business_card`
with just the changed fields.

### Dynamics & Physics

- `create_soft_body`: Add a Soft Body tag to an object. ✅
- `apply_dynamics`: Apply Rigid or Soft Body physics. ✅

### Rendering & Preview

- `render_frame`: Render a frame and save it to disk (file-based output only). ⚠️ (Works, but fails on large resolutions due to MemoryError: Bitmap Init failed. This is a resource limitation.)
- `render_preview`: Render a quick preview and return base64 image (for AI). ✅
- `snapshot_scene`: Capture a snapshot of the scene (objects + preview image). ✅

## Compatibility Plan & Roadmap

| Cinema 4D Version | Python Version | Compatibility Status | Notes                                             |
| ----------------- | -------------- | -------------------- | ------------------------------------------------- |
| R21 / S22         | Python 2.7     | ❌ Not supported     | Legacy API and Python version too old             |
| R23               | Python 3.7     | 🔍 Not planned       | Not currently tested                              |
| S24 / R25 / S26   | Python 3.9     | ⚠️ Possible (TBD)    | Requires testing and fallbacks for missing APIs   |
| 2023.0 / 2023.1   | Python 3.9     | 🧪 In progress       | Targeting fallback support for core functionality |
| 2023.2            | Python 3.10    | 🧪 In progress       | Aligns with planned testing base                  |
| 2024.0            | Python 3.11    | ✅ Supported         | Verified                                          |
| 2025.0+           | Python 3.11    | ✅ Fully Supported   | Primary development target                        |

### Compatibility Goals

- **Short Term**: Ensure compatibility with C4D 2023.1+ (Python 3.9 and 3.10)
- **Mid Term**: Add conditional handling for missing MoGraph and Field APIs
- **Long Term**: Consider optional legacy plugin module for R23–S26 support if demand arises

### Planned: ML Training Data Generation

The longer-term goal for this plugin is to support **automatic generation of input datasets for machine learning** based on Cinema 4D scenes and interactions. This will include:

- Capturing structured logs of user actions, object states and scene snapshots.
- Exporting curated sequences as reproducible training examples (e.g. JSON/npz datasets).
- Providing configuration hooks for different ML use cases (e.g. camera path prediction, layout suggestions, parameter tuning).

The `MLdataGEN` branch will be used as the staging area for experiments and API design before stabilizing a public tool interface.

## Recent Fixes

- Context Awareness: Implemented robust object tracking using GUIDs. Commands creating objects return context (guid, actual_name, etc.). Subsequent commands correctly use GUIDs passed by the test harness/server to find objects reliably.
- Object Finding: Reworked find_object_by_name to correctly handle GUIDs (numeric string format), fixed recursion errors, and improved reliability when doc.SearchObject fails.
- GUID Detection: Command handlers (apply_material, create_mograph_cloner, add_effector, apply_mograph_fields, set_keyframe, group_objects) now correctly detect if identifiers passed in various parameters (object_name, target, target_name, list items) are GUIDs and search accordingly.
- create_mograph_cloner: Fixed AttributeError for missing MoGraph parameters (like MG_LINEAR_PERSTEP) by using getattr fallbacks. Fixed logic bug where the found object wasn't correctly passed for cloning.
- Rendering: Fixed TypeError in render_frame related to doc.ExecutePasses. snapshot_scene now correctly uses the working base64 render logic. Large render_frame still faces memory limits.
- Registration: Fixed AttributeError for c4d.NilGuid.
