The Ball Socket Constraint constraints the limb in a cone starting from the joint

Inverse kinematics by Ego moose Doc explaining conical constraint if you look below:
https://drive.google.com/file/d/0B8NceKcllVYrOHRKcjVrUV93Qlk/view

Example gifs:
https://streamable.com/51obdq

Range of motion visualized:

https://streamable.com/vtsg0v

Constructor for the ball socket constraint:

```lua
BallSocketConstraint.new(Part,AngleOfWidth,AngleOfHeight)
```
Angles are in degrees.

```lua
--Example
local upperLegBallSocketConstraint = BallSocketConstraint.new(testBallSocketConstraint,30,30)
```