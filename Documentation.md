# Dashcode Documentation (v1.2.1)

Welcome to the official documentation for Dashcode, a Python library designed to simplify Geometry Dash level generation (compatible with 2.2+).

---

## Coordinate System

Dashcode uses a grid-based coordinate system aligned with the GD Editor.
* **1 Unit in code** = 1 Grid Square (30 pixels) in the editor.
* **Offsetting**: The library automatically applies a +15 offset to center objects perfectly within the grid cells.
* **Example**: `{"X": 10, "Y": 5}` places an object exactly 10 blocks right and 5 blocks up from the start.

---

## Built-in Object Aliases

You can use these names in the `addobject()` and `addprefab()` methods instead of raw IDs.

### Blocks and Hazards
| Alias | ID | Description |
| :--- | :--- | :--- |
| **block** | 1 | Basic square block |
| **spike** | 8 | Standard hazard |
| **yorb** | 36 | Yellow Orb |
| **monster** | 918 | Animated monster |
| **bush** | 128 | Decoration bush |
| **cloud** | 129 | Decoration cloud |

### Portals and Gamemodes
| Alias | ID | Gamemode |
| :--- | :--- | :--- |
| **p_cube** | 12 | Cube Portal |
| **p_ship** | 13 | Ship Portal |
| **p_ball** | 47 | Ball Portal |
| **p_ufo** | 111 | UFO Portal |
| **p_wave** | 660 | Wave Portal |
| **p_robot** | 745 | Robot Portal |
| **p_spider** | 1331 | Spider Portal |
| **p_swing** | 1933 | Swing Portal |

### Triggers and 2.2 Features
| Alias | ID | Description |
| :--- | :--- | :--- |
| **spawn** | 1268 | Spawn Trigger (v1.2.1 logic) |
| **alpha** | 1007 | Alpha Trigger |
| **toggle** | 1049 | Toggle Trigger |
| **rotate** | 1346 | Rotation Trigger |
| **zoom** | 1913 | Camera Zoom Trigger |
| **reverse** | 1912 | Reverse Trigger |
| **checkpoint** | 2063 | Platformer Checkpoint |
| **coin** | 1329 | User Coin |
| **end** | 3600 | Level End Trigger |

---

## Parameter Mapping

When passing the `params` dictionary, use these keys to map to internal GD data keys.

| Key | GD ID | Purpose |
| :--- | :--- | :--- |
| **Group** | 57 | Assigns a Group ID to an object |
| **TGroup** | 51 | Target Group (for triggers) |
| **ActivateGroup** | 56 | Group to be toggled (Toggle Trigger) |
| **Delay** | 63 | Delay in seconds (Spawn Trigger) |
| **SpawnTrigger** | 62 | Enable "Spawn Triggered" mode (1/0) |
| **MultiTrigger** | 87 | Enable "Multi Trigger" mode (1/0) |
| **Duration** | 10 | Effect time (seconds) |
| **Alpha** | 11 | Opacity (0.0 to 1.0) |
| **TouchTrigger** | 11 | Set to 1 for Touch Activation |
| **ScaleX / ScaleY** | 128 / 129 | Object scaling |
| **RotateDegrees** | 68 | Total rotation degrees |
| **Red / Green / Blue** | 7 / 8 / 9 | RGB Color channels |

---

## Timelines (v1.2.0)

The `build_timeline()` method allows you to script events chronologically.

**Syntax:**
```python
dashcode.build_timeline([
    {"Index": "wait", "Value": 1.0}, # Wait 1 second
    {"Index": "spawn", "Value": 10}, # Activate Group 10
    {"Index": "toggle", "Value": {"TGroup": 1, "ActivateGroup": 1, "Group":10}} # toggle trigger with group 10
])