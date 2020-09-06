Now EZ Fabrik comes with constraints in the form of objects which can be easily manipulated. These objects can be easily manipulated as it uses a Roblox part's with welds to set the axis of the constraints. 

An example can be seen in the gif below of the Rigid Constraint where the upper leg is pointing in the direction of the orange wedge part that is WeldConstrainted onto the hip allowing for constant pointing in a direction:

Same example:
Imgur: https://imgur.com/a/atAr0ka

Streamable link: https://streamable.com/rsduh8

The general script-based usage of the constraint system objects can be seen before:

1. To use them import the constraint objects in the ConstraintTypes folder like below:

```lua
-------------------Import all the Constraints Types-----------------

--BallSocketConstraint
local BallSocketConstraintPointer = ReplicatedStorage.Source.ObjectFolder.ConstraintTypes.BallSocketConstraint
local BallSocketConstraint = require(BallSocketConstraintPointer)


--HingeConstraint
local HingeConstraintPointer = ReplicatedStorage.Source.ObjectFolder.ConstraintTypes.HingeConstraint
local HingeConstraint = require(HingeConstraintPointer)

--Rigid Constraint
local RigidConstraintPointer = ReplicatedStorage.Source.ObjectFolder.ConstraintTypes.RigidConstraint
local RigidConstraint = require(RigidConstraintPointer)

----------------------------------------------------------------
```

2. Create the constraints like such:

```lua
local testBallSocketConstraint = lowerBody.Constraints.UpperLegConstraint
local upperLegBallSocketConstraint = BallSocketConstraint.new(testBallSocketConstraint,30,30)

local kneePart = lowerBody.Constraints.KneeConstraint
local lKneeHinge = HingeConstraint.new(kneePart,10,90)

local lLegPart = lowerBody.Constraints.LowerLegConstraint
local lLegHinge = HingeConstraint.new(lLegPart,90,120)
```

3. Then put the objects in a table according to which limb the constraint was made for:

```lua
local limbConstraintTable = {upperLegBallSocketConstraint,lKneeHinge,lLegHinge}
```

4. Then put that table into SetConstraints function to store the constraints

```lua
leftLegChain:IterateOnce(goalPosition,0.1)
leftLegChain:SetConstraints(limbConstraintTable)
```

From the previous tutorial, the full script is now like this:

```lua
--Example script for controlling the left leg of a model in the workspace

--Get service
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local RunService = game:GetService("RunService")

--Modules required
local IKControllerPointer = ReplicatedStorage.Source.ObjectFolder.LimbChain
local LimbChain = require(IKControllerPointer)

-------------------Import all the Constraints Types-----------------

--BallSocketConstraint
local BallSocketConstraintPointer = ReplicatedStorage.Source.ObjectFolder.ConstraintTypes.BallSocketConstraint
local BallSocketConstraint = require(BallSocketConstraintPointer)


--HingeConstraint
local HingeConstraintPointer = ReplicatedStorage.Source.ObjectFolder.ConstraintTypes.HingeConstraint
local HingeConstraint = require(HingeConstraintPointer)

--Rigid Constraint
local RigidConstraintPointer = ReplicatedStorage.Source.ObjectFolder.ConstraintTypes.RigidConstraint
local RigidConstraint = require(RigidConstraintPointer)

----------------------------------------------------------------


-- Pointers
local lowerBody = workspace.LowerBody

-- Obtain Motor6d's in left leg
local lHipToLegMotor = lowerBody.Hip.LUpperLeg
local lUpToKneeMotor = lowerBody.LeftLeg.LUpperLeg.LKnee
local lJKneeToLowMotor = lowerBody.LeftLeg.LKnee.LLowerLeg
local lLowToFeetMotor = lowerBody.LeftLeg.LLowerLeg.LFeet

--Store the motor6d in table
local motorTable = {lHipToLegMotor,lUpToKneeMotor,lJKneeToLowMotor,lLowToFeetMotor}
local leftLegChain = LimbChain.new(motorTable)

--Testing the constraint
local testBallSocketConstraint = lowerBody.Constraints.UpperLegConstraint
local upperLegBallSocketConstraint = BallSocketConstraint.new(testBallSocketConstraint,30,30)

local kneePart = lowerBody.Constraints.KneeConstraint
local lKneeHinge = HingeConstraint.new(kneePart,10,90)

local lLegPart = lowerBody.Constraints.LowerLegConstraint
local lLegHinge = HingeConstraint.new(lLegPart,90,120)
local limbConstraintTable = {upperLegBallSocketConstraint,lKneeHinge,lLegHinge}

--Set the constraints
leftLegChain:SetConstraints(limbConstraintTable)

--Test

--[[
    Then use the object to control the motor every heartbeat
    ]]
RunService.Heartbeat:Connect(function()
        
    --The Goal position
    local goalPosition = workspace.LTarget.Position

    leftLegChain:IterateOnce(goalPosition,0.1)
    leftLegChain:UpdateMotors()

end)

```


