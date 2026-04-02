# Dashcode Documentation (v1.2.8)

Welcome to the official documentation for **Dashcode**, a Python library designed to simplify Geometry Dash level generation (compatible with 2.2+).

---

## Coordinate System

Dashcode uses a grid-based coordinate system aligned with the GD Editor.
* **1 Unit in code** = 1 Grid Square (30 pixels) in the editor.
* **Offsetting**: The library automatically applies a +15 offset to center objects perfectly within the grid cells.
* **Example**: `{"X": 10, "Y": 5}` places an object exactly 10 blocks right and 5 blocks up from the start.

---

## API Reference (Methods)

### `Dashcode()`
Initializes the main class, creates the object list, and loads default ID/Parameter aliases.

### `.addobject(obj, params)`
Adds a single object to the level.
* **obj** (str | int): Alias (e.g., `"spike"`) or raw Object ID.
* **params** (dict): Dictionary of parameters (`X`, `Y` are required).
* **Returns**: The raw GD object string.

### `.editobject(obj, params)`
Modifies an existing object's properties.
* **obj** (str): The raw object string returned by `.addobject()` or `.addprefab()`.
* **params** (dict): New parameters to apply.
* **Mechanics**: Automatically removes the old object from the level and appends the updated version.
* **Returns**: The updated raw GD object string.

### `.removeobject(obj)`
Deletes an object from the internal level list.
* **obj** (str): The raw object string to be removed.

### `.addprefab(obj, params, prefab)`
Generates complex structures from a single object type.
* **obj** (str): Object type (e.g., `"block"`).
* **params** (dict): Base coordinates and dimensions (`EX` for length, `EY` for height).
* **prefab** (str): Prefab type:
    * `"wall"`: Vertical pillar.
    * `"platform"`: Horizontal line.
    * `"square"`: Filled rectangle.
    * `"corridor"`: Parallel floor and ceiling lines.
* **Returns**: A `list` of raw object strings created by the prefab.

### `.build_timeline(timeline)`
Scripts events chronologically using a list of triggers.
* **timeline** (list): List of dictionaries with `Index` and `Value`.
* Use `{"Index": "wait", "Value": 1.0}` to delay subsequent events.
* Check examples for more info about it

### `.export_gmd(filedata, filename="Level")`
Saves generated data into a `.gmd` file.
* Automatically handles file writing.

### `.decode_objects()`
Converts the internal object list into a raw GD-formatted string (separated by `;`).

### `.get_free_group()`
Scans the current level for used Group IDs (57) and returns the first available integer as a string.

### `.create_gmd_file(level_name, objects_string)`
The final packaging step:
1. Compresses data using `gzip`.
2. Encodes to URL-safe `base64`.
3. Wraps everything into a valid GD `.plist` XML structure.

---

## Built-in Object Aliases

| Category | Alias Examples |
| :--- | :--- |
| **Hazards** | `spike`, `monster`, `yorb` |
| **Deco** | `bush`, `cloud`, `coin` |
| **Gamemodes** | `p_cube`, `p_ship`, `p_ball`, `p_wave`, `p_swing` |
| **Triggers** | `alpha`, `toggle`, `spawn`, `zoom`, `reverse`, `end` |

---

## Parameter Mapping

Use these keys in the `params` dictionary to control object properties:

| Key | GD ID | Purpose |
| :--- | :--- | :--- |
| **Group** | 57 | Assign Object Group ID (supports lists) |
| **TGroup** | 51 | Target Group ID (for triggers) |
| **Duration** | 10 | Effect time in seconds |
| **Alpha** | 11 | Opacity (0.0 to 1.0) — **Works only for Alpha Triggers** |
| **ScaleX / ScaleY** | 128 / 129 | Object scaling |
| **RotateDegrees** | 68 | Total rotation |
| **Red / Green / Blue** | 7 / 8 / 9 | RGB Color channels |
| **Delay** | 63 | Spawn Trigger delay |

---

## Quick Start Example (v1.2.8)

```python
from dashcode import Dashcode

dc = Dashcode()

# 1. Create a wall prefab and assign it to Group 1
# Note: 'Alpha' in params won't hide blocks directly!
wall = dc.addprefab("block", {"X": 5, "Y": 0, "EY": 5, "Group": 1}, "wall")

# 2. Add an Alpha Trigger to hide Group 1
# Alpha: 0.0 (Invisible), Duration: 0.0 (Instant)
dc.addobject("alpha", {"X": 0, "Y": 0, "TGroup": 1, "Alpha": 0, "Duration": 0})

# 3. Add a finishing touch (Finish Line)
dc.addobject("end", {"X": 20, "Y": 0})

# 4. Export
raw = dc.decode_objects()
xml = dc.create_gmd_file("Update 1.2.8", raw)
dc.export_gmd(xml, "UpdateLevel")