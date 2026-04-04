# Dashcode Documentation (v1.5.2)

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

### `.create_prefab(name, params)`
Registers a new advanced prefab type for later use with `.addprefab()`.

* **name** (str): Unique name for the prefab (e.g., `"door"`).
* **params** (dict): Dictionary defining the prefab structure.

**How to create an advanced prefab:**

The `params` dictionary must contain `"advanced": True` and `"objs"` list.

**Variables:** Use keys like `"variable:value": 0` to make variables you can use later.

**Object parameters:** Use placeholders that get replaced when calling `.addprefab()`:
- `"custom"` → takes value from user's params (e.g., `{"X": "custom"}`)
- `"custom:plus:N"` → takes user's value and adds N (e.g., `{"ScaleX": "custom:plus:1"}`)
- `"variable:xxx"` → uses the dynamic group ID defined above
- `"freegroup"` → (works only for variables) takes the free group using `.get_free_group()`
* **Special object type:** Use `"obj": "custom"` to let the user specify the object type via `.addprefab()`'s `obj` parameter.
Check `\examples` for more info!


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

### `.build_timeline()`
Returns a powerful `Timeline` object to script events and object placement chronologically!

#### **Timeline Methods:**
* **`.spawn(group:str)`**: Adds a Spawn Trigger to the level that triggers a specific Group ID. It automatically uses the accumulated `delay`.
* **`.wait(seconds:float/int)`**: Increases the internal delay timer. Subsequent `.spawn()` calls will use this updated delay.
* **`.create_object(obj:str/int, params:dict)`**: Adds a physical object to the level. 
    * **Smart Placement**: If `X` and `Y` are missing in `params`, Dashcode automatically places objects in a row (starting at X: -1, Y: 5) to keep your level organized.
* **`.spawn_trigger_enabled`**: (Boolean) Set to `True` to enable `SpawnTrigger: 1` and `MultiTrigger: 1` for all generated spawn triggers (You can activate timeline manually using this!).
* **`.spawn_trigger_on_objects`**: (Boolean) Set to `True` to enable `SpawnTrigger: 1` and `MultiTrigger: 1` for all generated objects created using `.create_object()`.
* **`.spawn_group`**: (Int, Read-only) A group for all generated spawn triggers.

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

### `.add_variable(variable:int,value:int)`
Adds variable to the level as ItemId

### `.set_variable(variable:int,value:int,x:float,y:float,touchtrigger:bool)`
Adds Item edit trigger that edits/creates a variable

### `.if_variable(variable:int,value:int,x:float,y:float,touchtrigger:bool,truegid:int,falsegid:int,modtype:str)`
Adds Item compare trigger that compares variable with set value, also activates true group id (truegid) if it was true and activates false id (falsegid) if it was not. Also `modtype` is one of these: `["==",">","<",">=","<=","!="]`

### `.get_variable(variable:int)`
Just returns value of an variable

---

## Built-in Object Aliases

| Category | Alias Examples |
| :--- | :--- |
| **Hazards** | `spike`, `monster`, `yorb` |
| **Deco** | `bush`, `cloud`, `coin` |
| **Gamemodes** | `p_cube`, `p_ship`, `p_ball`, `p_wave`, `p_swing` |
| **Triggers** | `alpha`, `toggle`, `spawn`, `zoom`, `reverse`, `end` |

All object ids in python format:
```python
self.objectids = {
            "block": 1, "spike": 8, "yorb": 36, "coin": 1329,
            "monster": 918, "bush": 128, "cloud": 129,
            "alpha": 1007, "toggle": 1049, "rotate": 1346, "static_camera":1914,
            "zoom": 1913, "reverse": 1912, "move": 901, "adv_follow":3016,
            "checkpoint": 2063,
            "spawn": 1268,
            "end": 3600,
            "p_blue": 10, "p_yellow": 11, "p_green": 2926,
            "p_cube": 12, "p_ship": 13, "p_ball": 47, "p_ufo": 111,
            "p_wave": 660, "p_robot": 745, "p_spider": 1331, "p_swing": 1933,
            "h_block": 1859, "d_block": 1755, "f_block": 2866,
            "item_edit": 3619, "item_compare": 3620, "item_display": 1615,
        }
```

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

All parameters in python format:
```python
self.params = {
            "NoTouch": 13,
            "Hide": 12,
            "Group": 57,
            "TGroup": 51,
            "MoveX": 28,
            "MoveY": 29,
            "LockToPX": 34,
            "LockToPY": 35,
            "UseTarget": 36,
            "TMoveGroup": 39,
            "Duration": 10,
            "Alpha": 11,
            "TouchTrigger": 11,
            "ActivateGroup": 56,
            "ScaleX": 128,
            "ScaleY": 129,
            "Zoom": 107,
            "Rotation":6,
            "RotateDegrees": 68,
            "Times360": 69,
            "LockRot": 70,
            "Red": 7,
            "Green": 8,
            "Blue": 9,
            "Fade": 10,
            "Delay":63,
            "TargetColor": 23,
            "SpawnTrigger": 62,
            "MultiTrigger": 87,
            "X": 2,
            "Y": 3,
            "ItemA": 80,
            "ItemB": 95,
            "TItemId": 51,
            "ItemValue": 77,
            "ItemModType": 476,
            "ItemMod": 479,
            "Comparison": 88,
            "2ItemMod":483,
            "2TGroup":71,
            "AdvFollow_Delay":292,
            "FollowGid":71,
            "MaxSpeed":298,
            "MaxRange":308,
            "UseP1":138,
            "UseP2":200,
            "UseCenter":201,
            "Static_TGroup":71,
            "ExitStatic":110,
            "ExitInstant":465
        }
```

---

## Quick Start Example (v1.2.8)

```python
from dashcode import Dashcode

dc = Dashcode()

# 1. Create a wall prefab and assign it to Group 1
wall = dc.addprefab("block", {"X": 5, "Y": 0, "EY": 5, "Group": 1}, "wall")

# 2. Add an Alpha Trigger to hide Group 1
# Alpha: 0 (Invisible), Duration: 0 (Instant)
dc.addobject("alpha", {"X": 0, "Y": 0, "TGroup": 1, "Alpha": 0, "Duration": 0})

# 3. Add a finishing touch (Finish Line)
dc.addobject("end", {"X": 20, "Y": 0})

# 4. Export
raw = dc.decode_objects()
xml = dc.create_gmd_file("quick_example", raw)
dc.export_gmd(xml, "quickexample")