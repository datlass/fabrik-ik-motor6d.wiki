The Ball Socket Constraint constraints the limb in a cone starting from the joint

Inverse kinematics by Ego moose Doc explaining conical constraint if you look below:
https://drive.google.com/file/d/0B8NceKcllVYrOHRKcjVrUV93Qlk/view

Constructor for the ball socket constraint:

```lua
BallSocketConstraint.new(Part,AngleOfWidth,AngleOfHeight)
```
Angles are in degrees.

```lua
--Example
local upperLegBallSocketConstraint = BallSocketConstraint.new(testBallSocketConstraint,30,30)
```