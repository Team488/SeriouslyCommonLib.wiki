# Robot

The origin is the center of the robot. The robot forward is positive x. The robot right is positive y. The robot turning counter-clockwise is the positive direction for rotation.

![robot_frame](https://github.com/Team488/SeriouslyCommonLib/assets/399279/79b0c1cc-2ea0-48e6-b3a9-c8bef3e42622)


# Field

Our field reference has the origin on the blue side of the field with the X axis running along the length of the field and the y axis running the short side of the field. This frame doesn't change regardless of what alliance our robot is on. 

![field_reference](https://github.com/Team488/SeriouslyCommonLib/assets/399279/4dbf363b-c22e-42a6-9e89-72881beac4fb)

This means for example that an auto program driving in field co-ordinates would need to use different co-ordinates on red vs blue.

