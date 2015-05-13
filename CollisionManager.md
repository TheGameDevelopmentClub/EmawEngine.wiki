CollisionManager provides the necessary functionality for checking and managing of collisions. It allows us to check collisions between two moving objects, moving object with floor/ceiling and moving object with walls in XZ surface.

###Properties###
| Type | Name | Description |
|:------------- |:--------------|:-------|
| Wall2D ** | xzWalls | Array of pointers to walls in XZ surface |
| int | xzCounter | Number of walls in XZ surface |
| int | level | Level ID |
| float | floor | Floor Y coordinate |
| float | ceiling | Ceiling Y coordinate |
| list<MovingCollidable*> | movingCollidables | List of moving collidables |

###Methods###
| Access | Name | Description |
|:------------- |:--------------|:-------|
| Private | checkMovingCollisionsInner() | Inner checking collisions between moving collidables |
| Public | addMovingCollidable(MovingCollidable* mc) |  |
| Public |  |  |
| Public |  |  |
| Public |  |  |
| Public |  |  |
| Public |  |  |
| Public |  |  |