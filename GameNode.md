A SceneGraphNode used to represent the root of the Scene Graph.

###Inheritance Hierarchy###
Inherits public [SceneGraphNode](https://github.com/TheGameDevelopmentClub/EmawEngine/wiki/SceneGraphNode)

###Syntax###
    class GameNode

###Constructors###
| Access | Name | Description |
|:------------- |:--------------|:-------|
| Public | GameNode() | Default constructor |
| Public | ~GameNode() | Default destructor |

###Properties###
| Access | Name | Description |
|:------------- |:--------------|:-------|
| Private | children | Vector of pointers to [SceneGraphNodes](https://github.com/TheGameDevelopmentClub/EmawEngine/wiki/SceneGraphNode). |
| Private | gdi | Pointer to GraphicsDeviceInterface. |
| Private | transform | Pointer to Transform object. |

###Methods###
| Access | Name | Description |
|:------------- |:--------------|:-----------------------|
| Public | addChild(SceneGraphNode* child) | Adds child to the children vector. |
| Public | render() | Render's the object the [SceneGraphNode](https://github.com/TheGameDevelopmentClub/EmawEngine/wiki/SceneGraphNode) represents. |
| Public | setGraphicsDeviceInterface(GraphicsDeviceInterface*) | Sets the gdi pointer to a GraphicsDeviceInterface. |
| Public | update(D3DXMATRIX* otherTransform) | Updates the [SceneGraphNode's](https://github.com/TheGameDevelopmentClub/EmawEngine/wiki/SceneGraphNode) Transform by applying the passed in transformation matrix |

###Remarks###
None.

See also:  
None.