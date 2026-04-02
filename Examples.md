Dashcode examples (1.2.4):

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

decoded = dc.decode_objects()
filedata = dc.create_gmd_file("basic_example", decoded)

# creating .gmd file

dc.export_gmd(filedata,"basic_example")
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
filedata = dashcode.create_gmd_file("prefab_example", decoded)

# creating .gmd file

dashcode.export_gmd(filedata,"prefab_example")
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
        {"Index":"block","Value":{"X":5,"Y":5}}, # you can also add any object from objects dict!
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
filedata = dashcode.create_gmd_file("timeline_example", decoded)

# creating .gmd file

dashcode.export_gmd(filedata,"timeline_example")
```