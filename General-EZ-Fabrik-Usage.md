General EZ Fabrik IK Usage:

1. Download the latest release and open the place file MechTest.rbxlx

1. Transfer the source in the ReplicatedStorage from that place to your own project's ReplicatedStorage. 
Only the IKAnimation and ObjectFolder is needed. Change the requirement in the LimbChain module to match the placement of the Fabrik Module if needed.

![](https://i.imgur.com/252gw6d.png)

3. Create a local or server script depending on if you want to control the rig's motors locally or on the server

1. In this script require the LimbChain Object Module as below

```lua
--Get service
local ReplicatedStorage = game:GetService("ReplicatedStorage")

--Modules required
local IKControllerPointer = ReplicatedStorage.Source.ObjectFolder.LimbChain
local LimbChain = require(IKControllerPointer)
```

5. Obtain all your current model's Motor6d's joints that you want to control in a chain and store them in a table from the initial joint that is not moving towards the end (makes sure the joints are in the correct order and follow the Rig chain). Also, make sure the Motor6d's Parent is it's Part0 Connection!! The rotation of the Motor6d depends on the Part0 CFrame.

```lua
-- Pointers
local lowerBody = workspace.LowerBody

-- Obtain Motor6d's in left leg
local lHipToLegMotor = lowerBody.Hip.LUpperLeg
local lUpToKneeMotor = lowerBody.LeftLeg.LUpperLeg.LKnee
local lJKneeToLowMotor = lowerBody.LeftLeg.LKnee.LLowerLeg
local lLowToFeetMotor = lowerBody.LeftLeg.LLowerLeg.LFeet

--Store the motor6d in table
local motorTable = {lHipToLegMotor,lUpToKneeMotor,lJKneeToLowMotor,lLowToFeetMotor}
```

6. Then initialize the LimbChain object with the table of motor6D's

```lua
--Initialize the LimbChain object
local leftLegChain = LimbChain.new(motorTable)
```

7. Then do this in a heartbeat loop to run every frame the process of 1 iteration of FABRIK forwards and backwards and 1 update of the motor6d rotation. Keep in mind that the iterate function operates like this:

```lua
--If the FABRIK generated limb vectors goal position
--Exceeds the tolerance level then it will iterate
--If not then Forwards and Backwards will not occur
--The function will just measure the distance and not iterate
 leftLegChain:IterateOnce(targetPosition,tolerance)
```

```lua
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

8. Congratulations! Your limb should function like the showcase. However if not then please comment on the thread and highlight the issue on GitHub of the problem. Anyways the full script for using the limb chain object is below:


```lua
--Example script for controlling the left leg of a model in the workspace

--Get service
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local RunService = game:GetService("RunService")

--Modules required
local IKControllerPointer = ReplicatedStorage.Source.ObjectFolder.LimbChain
local LimbChain = require(IKControllerPointer)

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
