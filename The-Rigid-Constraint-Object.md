If you don't want a limb to rotate you've come to the right place as the rigid constraint will do that for you:

1. Constrain to a part's axis

https://streamable.com/rsduh8

2. Make the motor6d not move

https://streamable.com/7yz64f

Here are the parameters:

```lua
--Example 1 
local upperLegRigidJoint = RigidConstraint.new(Part)


--For example 2
local upperLegRigidJoint = RigidConstraint.new(PartOrLimbChain,LimbNumber)
```

For example, 2 ensure the LimbNumber correspond to the vector limb being chosen like such:


```lua
--Create the limb chain object
local motorTable = {lHipToLegMotor,lUpToKneeMotor,lJKneeToLowMotor,lLowToFeetMotor}
local leftLegChain = LimbChain.new(motorTable,true)

--Constraint the limb from lHipToLegMotor joint to lUpToKneeMotor joint
local upperLegRigidJoint = RigidConstraint.new(leftLegChain,1)
```

Then as always make sure the constraint goes in the corresponding vector limb in the constraint table

```lua
local limbConstraintTable = {upperLegRigidJoint}
```