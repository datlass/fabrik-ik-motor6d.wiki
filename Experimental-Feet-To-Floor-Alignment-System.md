Currently, the LimbChain Object has an optional 2nd parameter that is a bool value that will include the last limb of the limb chain which by default is the feet.

![Feet Position to Joint C0](https://i.imgur.com/rJz92Cl.png)

```lua
--Parameters
LimbChain.new(Motor6DTable,IncludeAppendage)

--Example usage
--Store the motor6d in table
local motorTable = {lHipToLegMotor,lUpToKneeMotor,lJKneeToLowMotor,lLowToFeetMotor}
local leftLegChain = LimbChain.new(motorTable,true)
```

Moreover, it's also a good idea to make the feet rigid and not move like a normal limb or else it will display weird behavior. This can be done by adding a rigid constraint into the limb Constraint table

```lua
local rigidFeet = RigidConstraint.new(leftLegChain,4)

local limbConstraintTable = {upperLegBallSocketConstraint,lKneeHinge,lLegHinge,rigidFeet}
```

This will make it so that the limb chain will try to center itself around the feet instead of around the ankle joint allowing for better procedural animation support.

Then the update motors has a new optional variable known as floor Normal
```
LimbChain:UpdateMotors(floorNormal)
```

This ties into how the foot is visually moved in update motors as seen in below's code. This is to try and make the foot align according to the floor. However, if no floorNormal input is made it will assume Vector3.new(0,1,0) is the floor normal.

```lua
            if self.IncludeAppendage == true and i == iterateUntil then
                local previousLimbPart = self.Motor6DTable[#self.Motor6DTable].Parent
                local previousLimbCF = previousLimbPart.CFrame
                local empty = Vector3.new()
                --self.Motor6DTable[#self.Motor6DTable].C0 = CFrame.new()

                --Make feet point upright to floor
                --If not inputted then make feet points up towards sky
                local upright = floorNormal
                if upright == nil then
                    upright = Vector3.new(0,1,0)
                end

                --Obtain the CFrame operations needed to rotate the limb to the goal
                local undoPreviousLimbCF = previousLimbCF:Inverse()*CFrame.new(motorPosition)
                local rotateLimbCF =CFrame.fromMatrix(empty,previousLimbCF.RightVector,upright)
            
                --Changes the current motor6d through c0
                self.Motor6DTable[i].C0 = undoPreviousLimbCF*rotateLimbCF
    
            end
```

This system is very not robust meaning that it won't probably work for your own rig until several adjustments have been made by yourself. Moreover, the foot isn't bound by any constraints so it might look really weird clipping through the floor and itself. Currently, I don't have a better idea of implementing an appendage system so maybe work it out on your own and create a pull request if you have a better system or reply on the dev forums if you do.