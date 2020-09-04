The hinge constraint operates well like a hinge:

https://streamable.com/4g39ly

These are the parameters for the constructor

```lua
HingeConstraint.new(Part,AngleOfElevation,AngleOfDepression)
``` 

The angle of elevation corresponds to the part's UpVector

```lua
--Example implementation
local lKneeHinge = HingeConstraint.new(kneePart,10,90)

```

