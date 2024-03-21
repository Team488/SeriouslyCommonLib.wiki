# Robot

The origin is the center of the robot. The robot forward is positive x. The robot left is positive y. The robot turning counter-clockwise is the positive direction for rotation.

![robot_frame](https://github.com/Team488/SeriouslyCommonLib/assets/399279/35e9ab3f-8f6b-408b-95c8-dbfad4d0dd7a)


# Field

Our field reference has the origin on the blue side of the field with the X axis running along the length of the field and the y axis running the short side of the field. This frame doesn't change regardless of what alliance our robot is on. 

![field_reference](https://github.com/Team488/SeriouslyCommonLib/assets/399279/267bd403-c3d9-4c5f-bc71-1813839808c3)

This means for example that an auto program driving in field co-ordinates would need to use different co-ordinates on red vs blue.

