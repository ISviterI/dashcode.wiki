Dashcode examples:

Example 1 (Spikes and orbs):
```python
from dashcode import Dashcode
dc = Dashcode()

# building level with orbs and spikes
for i in range(10):
    dc.addobject("spike", {"X": 4+i, "Y": 0})

dc.addobject("yorb", {"X": 5, "Y": 1})
dc.addobject("yorb", {"X": 10, "Y": 2})

# converting it in .gmd file

objstring = dc.decode_objects()
filedata = dc.create_gmd_file("Example1", "Doesn't matter", objstring)

# creating .gmd file

with open(f"example1.gmd", "w", encoding="utf-8") as f:
    f.write(filedata)
```

Example 2 (prefab):
```python
# getting library

from dashcode import Dashcode

dashcode = Dashcode()

# building level

dashcode.addobject("end",{"X": 5, "Y": 1, "TouchTrigger":1})
# prefab:
dashcode.addprefab("block", {"X":2,"Y":0, "EY": 10}, "wall")

# decoding and creating level

decoded = dashcode.decode_objects()
filedata = dashcode.create_gmd_file("prefab_example", "Doesn't matter", decoded)

# creating .gmd file

with open(f"prefab_example.gmd", "w", encoding="utf-8") as f:
    f.write(filedata)
```

Example 3 (Timeline):
```python
# getting library

from dashcode import Dashcode

dashcode = Dashcode()

# building level

dashcode.addobject("end",{"X": 5, "Y": 2, "TouchTrigger":1})
dashcode.addprefab("block", {"X": 7, "Y": 0, "Group":1, "EY": 5}, "wall")

# building timeline

dashcode.build_timeline(
    [
        {"Index":"toggle","Value":{"TGroup":1,"Group":2,"SpawnTrigger":1,"MultiTrigger":1}}, # toggle trigger that will destroy the wall
        {"Index":"toggle","Value":{"TGroup":1,"Group":3,"SpawnTrigger":1,"MultiTrigger":1,"ActivateGroup":1}}, # toggle trigger that brings the wall back
        {"Index":"wait","Value":0.5}, # wait so it won't activate at the start
        {"Index":"spawn","Value":2}, # spawn trigger that destroys the wall
        {"Index":"wait","Value":0.5}, # wait so next spawn trigger won't activate immediately
        {"Index":"spawn","Value":3}, # spawn trigger that brings the wall back
    ]
)

# decoding and creating level

decoded = dashcode.decode_objects()
filedata = dashcode.create_gmd_file("timeline_example", "Doesn't matter", decoded)

# creating .gmd file

with open(f"timeline_example.gmd", "w", encoding="utf-8") as f:
    f.write(filedata)
```