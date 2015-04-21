Abstract class representing a node in the scene graph.

###Inheritance Hierarchy###
None

###Syntax###
    class SceneGraphNode

###Constructors###
None

###Properties###
| Access | Name | Description |
|:------------- |:--------------|:-------|
| Protected | children | Vector of pointers to SceneGraphNodes. |
| Protected | transform | Pointer to Transform object. |
| Protected | gdi | Pointer to GraphicsDeviceInterface. |

###Methods###
| Access | Name | Description |
|:------------- |:--------------|:------------|
| Abstract Public | update(D3DXMATRIX*) | Updates the SceneGraphNode's Transform by applying the passed in transformation matrix |
| Abstract Public | render() | Render's the object the SceneGraphNode represents. |
| Abstract Public | setGraphicsDeviceInterface(GraphicsDeviceInterface*) | Sets the gdi pointer to a GraphicsDeviceInterface. |
 

###Remarks###
None.

See also:  
None.