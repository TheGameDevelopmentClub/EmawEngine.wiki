Wall2D is representation of 3D Wall in 2D space XZ. Every wall is perpendicular on XZ surface, which means it is parallel to axis Y. It is represented as two points A and B in 2D space.

###Properties###
| Type | Name | Description |
|:------------- |:--------------|:-------|
| float | xa | x coordination of point A |
| float | ya | z coordination of point A |
| float | xa | x coordination of point B |
| float | za | z coordination of point B |

###Methods###
| Access | Name | Description |
|:------------- |:--------------|:-------|
| Public | collide(mc) | Computing collision with moving object |