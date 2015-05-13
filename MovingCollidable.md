MovingCollidable is a representation of moving object, that can collide with other objects or walls. Most of its methods are virtual and they have to be implemented in concrete objects. Objects are taken as cylindric based for XZ collisions.

###Methods###
| Access | Name | Description |
|:------------- |:--------------|:-------|
| Public | collide(mc) | Computing collision with another moving collidable |
| Public Virtual | getX() | Returns x coordination of actual head's position |
| Public Virtual | getY() | Returns y coordination of actual head's position |
| Public Virtual | getZ() | Returns z coordination of actual head's position |
| Public Virtual | getLastX() | Returns x coordination of last head's position |
| Public Virtual | getLastY() | Returns y coordination of last head's position |
| Public Virtual | getLastZ() | Returns z coordination of last head's position |
| Public Virtual | pushBack() | Push back from collision to last position |
| Public Virtual | pushBack(x, y, z) | Push back from collision to concrete position |
| Public Virtual | getRadius() | Returns radius of the cylinder |
| Public Virtual | getHeight() | Returns height of the cylinder |