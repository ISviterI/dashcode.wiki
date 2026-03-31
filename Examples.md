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