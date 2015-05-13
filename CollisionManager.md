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
| Public | addMovingCollidable(mc) | Adding moving collidable mc |
| Public | removeMovingCollidable(mc) | Removing moving collidable mc |
| Public | checkCollisions() | Checking of collisions for all moving collidables |
| Public | checkXZCollisions() | Checking of wall collisions for all moving collidables |
| Public | checkYCollisions() | Checking of floor/ceiling collisions for all moving collidables |
| Public | checkCollisions(mc) | Checking of collisions for single moving collidable |
| Public | checkXZCollisions(mc) | Checking of wall collisions for single moving collidabl |
| Public | checkYCollisions(mc) | Checking of floor/ceiling collisions for single moving collidable |
| Public | checkMovingCollisions() | Checking of collisions between moving collidables |
| Public | loadLevel(id) | Loading of static collision setting for level |