# Dashcode Documentation (v1.2.4)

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

### `.addprefab(obj, params, prefab)`
Generates complex structures from a single object type.
* **obj** (str): Object type (e.g., `"block"`).
* **params** (dict): Base coordinates and dimensions (`EX` for length, `EY` for height).
* **prefab** (str): Prefab type:
    * `"wall"`: Vertical pillar.
    * `"platform"`: Horizontal line.
    * `"square"`: Filled rectangle.
    * `"corridor"`: Parallel floor and ceiling lines.

### `.build_timeline(timeline)`
Scripts events chronologically using a list of triggers.
* **timeline** (list): List of dictionaries with `Index` and `Value`.
* Use `{"Index": "wait", "Value": 1.0}` to delay subsequent events.

### `.export_gmd(filedata, filename="Level")`
**New in v1.2.3!** Saves generated data into a `.gmd` file.
* Automatically handles file writing.
* Ready for import into Geometry Dash via save managers.

### `.decode_objects()`
Converts the internal object list into a raw GD-formatted string (separated by `;`).

### `.get_free_group()`
Finds a free group int and returs it.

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
| **Group** | 57 | Assign Object Group ID |
| **TGroup** | 51 | Target Group ID (for triggers) |
| **Duration** | 10 | Effect time in seconds |
| **Alpha** | 11 | Opacity (0.0 to 1.0) |
| **ScaleX / ScaleY** | 128 / 129 | Object scaling |
| **RotateDegrees** | 68 | Total rotation |
| **Red / Green / Blue** | 7 / 8 / 9 | RGB Color channels |
| **Delay** | 63 | Spawn Trigger delay |

---

## Quick Start Example (v1.2.4)

```python
from dashcode import Dashcode

dc = Dashcode()

# 1. Add a platform 10 blocks long
dc.addprefab("block", {"X": 0, "Y": 0, "EX": 10}, "platform")

# 2. Add a jump orb
dc.addobject("yorb", {"X": 5, "Y": 1})

# 3. Generate and Export
raw = dc.decode_objects()
xml = dc.create_gmd_file("My Level", raw)
dc.export_gmd(xml, "MyLevel") # Creates MyLevel.gmd