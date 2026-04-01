
# Dashcode Documentation

Welcome to the official documentation for Dashcode, a Python library designed to simplify Geometry Dash level generation (compatible with 2.2+).

---

## Coordinate System

Dashcode uses a grid-based coordinate system aligned with the GD Editor.
* 1 Unit in code = 1 Grid Square (30 pixels) in the editor.
* Offsetting: The library automatically applies a +15 offset to center objects perfectly within the grid cells.
* Example: {"X": 10, "Y": 5} places an object exactly 10 blocks right and 5 blocks up from the start.

---

## Built-in Object Aliases

You can use these names in the addobject() method instead of raw IDs.

### Blocks and Hazards
| Alias | ID | Description |
| :--- | :--- | :--- |
| block | 1 | Basic square block |
| spike | 8 | Standard hazard |
| monster | 918 | Animated monster |
| bush | 128 | Decoration |
| cloud | 129 | Decoration |

### Portals and Gamemodes
| Alias | ID | Gamemode |
| :--- | :--- | :--- |
| p_cube | 12 | Cube Portal |
| p_ship | 13 | Ship Portal |
| p_ball | 47 | Ball Portal |
| p_ufo | 111 | UFO Portal |
| p_wave | 660 | Wave Portal |
| p_robot | 1331 | Robot Portal |
| p_spider | 1334 | Spider Portal |
| p_swing | 1933 | Swing Portal |

### Triggers and 2.2 Features
| Alias | ID | Description |
| :--- | :--- | :--- |
| checkpoint | 2063 | Platformer Checkpoint |
| coin | 1329 | User Coin |
| end | 3600 | Level End Trigger |
| reverse | 1912 | Reverse Trigger |
| alpha | 1007 | Alpha Trigger |
| rotate | 1346 | Rotation Trigger |

---

## Parameter Mapping

When passing the params dictionary, use these keys. Dashcode maps them to the internal GD data keys.

| Key | GD ID | Purpose |
| :--- | :--- | :--- |
| Group | 57 | Assigns a Group ID to an object |
| TGroup | 51 | Target Group (for triggers) |
| Duration | 10 | Effect time (seconds) |
| Alpha | 11 | Opacity (0.0 to 1.0) |
| TouchTrigger | 11 | Set to 1 for Touch Activation |
| ScaleX | 128 | Width scaling |
| ScaleY | 129 | Height scaling |
| RotateDegrees | 68 | Total rotation for Rotate Trigger |
| NoTouch | 13 | Disables touch interaction |
| Hide | 11 | Hides object |

## Prefabs

| Key | Params | Purpose | Req Parameters |
| :--- | :--- | :--- | :--- |
| Wall | Y | Creates a wall | X,Y,EY |
| Platform | X | Creates a platform or floor | X,Y,EX |
| Square | X,Y | Creates a square of objects | X,Y,EX,EY |
| Corridor | X | Creates a corridor | X,Y,EX,Y |

---

## Methods API

### addobject(obj_name, params)
The primary method to add an object to the level.
* obj_name: (String) Use an alias from the table above or a raw ID (e.g., "1").
* params: (Dictionary) Keys from the Parameter Mapping table.

### setobjects(custom_dict)
Override or extend the default object library.
```python
from dashcode import Dashcode
Dashcode.setobjects({"spike": 8, "slope": 1743})
```

### setparams(custom_dict)
Override the parameter mapping if new IDs are discovered.

### decode_objects()
Returns the compiled level string ready for .gmd or level data injection.

### addprefab(obj_name:str,params:dict,prefab:str)
Adds object(s) with prefab parameters

---

## IMPORTANT
Many objects and parameters was typed by an AI with ids
so ids for objects/parameters can be wrong!
BUT you can always just use ids instead of their names!