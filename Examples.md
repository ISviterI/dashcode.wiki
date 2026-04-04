Dashcode examples (1.5.1):

## Example 1 (Spikes and orbs):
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

## Example 2 (prefabs):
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

## Example 3 (Timeline):
```python
# 1.3.0 UPDATE CHANGED TIMELINES! OLD CODE MAY NOT WORK!

# getting library

from dashcode import Dashcode

dashcode = Dashcode()

# building level

dashcode.addobject("end",{"X": 5, "Y": 2, "TouchTrigger":1})
dashcode.addprefab("block", {"X": 7, "Y": 0, "Group":1, "EY": 5}, "wall")

# creating timeline
tl = dashcode.build_timeline()
# setup:
tl.spawn_trigger_enabled = True # it will enable SpawnTrigger and MultiTrigger on all spawn triggers created with .spawn() (you can activate timelines manually with this)
tl.spawn_trigger_on_objects = True # it will enable SpawnTrigger and MultiTrigger on all objects created with .create_object()
tl.create_object("block",{"X":5,"Y":1.1}) # timelines can create objects using this!
tl.create_object("toggle",{"TGroup":1,"Group":3}) # toggle trigger that destroys the wall
tl.create_object("toggle",{"TGroup":1,"Group":4, "ActivateGroup":1}) # toggle trigger that brings the wall back
# timeline:
tl.spawn(3) # activates group 3 (toggle trigger that destroys the wall)
tl.wait(0.5) # waits 0.5 seconds
tl.spawn(4) # activates group 4 (toggle trigger that brings the wall back)
# done!

dashcode.addobject("spawn",{"X":5,"Y":1.2,"TouchTrigger":1,"TGroup":tl.spawn_group}) # adding spawn trigger that will activate the timeline
dashcode.addobject("h_block",{"X":5,"Y":1.3}) # adding h block so the player doesn't die when we jump in the block

# decoding and creating level

decoded = dashcode.decode_objects()
filedata = dashcode.create_gmd_file("timeline_example", decoded)

# creating .gmd file

dashcode.export_gmd(filedata,"timeline_example")
```

## Example 4 (Variables):
```python
# getting library

from dashcode import Dashcode

dashcode = Dashcode()

# building level

dashcode.addobject("end",{"X": 10, "Y": 5}) # end trigger
dashcode.addprefab("block", {"X": 7, "Y": 0, "Group":1, "EY": 5}, "wall") # wall
# toggle triggers
dashcode.addobject("toggle",{"TGroup":1,"Group":3, "SpawnTrigger":1,"MultiTrigger":1,"X":-1,"Y":3}) # toggle trigger that destroys the wall
dashcode.addobject("toggle",{"TGroup":1,"Group":4, "ActivateGroup":1, "SpawnTrigger":1,"MultiTrigger":1,"X":-2,"Y":3}) # toggle trigger that brings the wall back
# blocks to hit
dashcode.addobject("block",{"X":3,"Y":1.1}) # block to hit
dashcode.addobject("block",{"X":5,"Y":1.1}) # block to hit after
# adding variable
dashcode.add_variable(1,0) # creating variable 1 with value 0
# making some triggers
dashcode.set_variable(variable=1,value=2,x=3,y=1.2,touchtrigger=True) # item edit trigger that sets variable 1 to value 2 so the wall will destroy when we hit the next block
dashcode.if_variable(variable=1,value=2,x=5,y=1.2,touchtrigger=True, truegid=3,falsegid=4,modtype="==") # item compare trigger that destroys the wall if the value of variable 1 is 2
# h
dashcode.addobject("h_block",{"X":3,"Y":1.2}) # adding h block so the player doesn't die when we jump in the block
dashcode.addobject("h_block",{"X":5,"Y":1.2}) # same

# decoding and creating level

decoded = dashcode.decode_objects()
filedata = dashcode.create_gmd_file("variables_example", decoded)

# creating .gmd file

dashcode.export_gmd(filedata,"variables_example")
```

## Example 5 (Advanced prefabs):
```python
# getting library

from dashcode import Dashcode

dashcode = Dashcode()

# building level

dashcode.create_prefab("door", { # THIS PREFAB IS ALREADY IN THE self.prefabs DICTIONARY, IT'S JUST HERE FOR EXAMPLE
"advanced":True,
"variable:offgroup":dashcode.get_free_group(),
"variable:ongroup":int(dashcode.get_free_group())+1,
"variable:doorgroup":int(dashcode.get_free_group())+2,
"objs":[
                {"obj":"collision_state","params":
                    {
                    "X":"custom",
                    "Y":"custom",
                    "ScaleX":"custom:plus:1",
                    "ScaleY":"custom",
                    "TGroup":"variable:offgroup",
                    "2TGroup":"variable:ongroup",
                    },
                },
                {"obj":"custom","params":
                    {
                        "X":"custom",
                        "Y":"custom",
                        "ScaleX":"custom",
                        "ScaleY":"custom",
                        "Group":"variable:doorgroup",
                    },
                },
                {"obj": "toggle", "params":
                    {
                        "X": -2,
                        "Y": 1,
                        "SpawnTrigger":1,
                        "MultiTrigger":1,
                        "TGroup":"variable:doorgroup",
                        "Group":"variable:ongroup"
                    },
                 },
                {"obj": "toggle", "params":
                    {
                        "X": -3,
                        "Y": 1,
                        "SpawnTrigger": 1,
                        "MultiTrigger": 1,
                        "ActivateGroup":1,
                        "TGroup": "variable:doorgroup",
                        "Group": "variable:offgroup"
                    },
                 },
            ]})

# Use the door prefab
dashcode.addprefab("block", {"X": 10, "Y": 0, "ScaleY":5}, "door")
# decoding and creating level

decoded = dashcode.decode_objects()
filedata = dashcode.create_gmd_file("adv_prefab_example", decoded)

# creating .gmd file

dashcode.export_gmd(filedata,"adv_prefab_example")
```