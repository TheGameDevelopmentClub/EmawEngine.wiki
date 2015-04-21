A SceneGraphNode used to represent an instance of a model in the Scene Graph.

###Inheritance Hierarchy###
Inherits public [SceneGraphNode](https://github.com/TheGameDevelopmentClub/EmawEngine/wiki/SceneGraphNode)

###Syntax###
    class ModelNode

###Constructors###
| Access | Name | Description |
|:------------- |:--------------|:-------|
| Public | ModelNode() | Default constructor |
| Public | ModelNode(Model* m) | Sets the model to the model parameter m. |
| Public | ~ModelNode() | Default destructor |

###Properties###
| Access | Name | Description |
|:------------- |:--------------|:-------|
| Private | children | Vector of pointers to [SceneGraphNodes](https://github.com/TheGameDevelopmentClub/EmawEngine/wiki/SceneGraphNode). |
| Private | gdi | Pointer to GraphicsDeviceInterface. |
| Private | m_Model | Pointer to model. |
| Private | m_Transform | Pointer to Transform object. |
| Private | m_VertBuffer | Pointer to ID3D11Buffer containing model vertices. |
| Private | posX | Pointer to float representing instance's x position. |
| Private | posY | Pointer to float representing instance's y position. |
| Private | posZ | Pointer to float representing instance's z position. |
| Private | rotX | Pointer to float representing instance's x rotation. |
| Private | rotY | Pointer to float representing instance's y rotation. |
| Private | rotZ | Pointer to float representing instance's z rotation. |
| Private | scaleX | Pointer to float representing instance's x scale. |
| Private | scaleY | Pointer to float representing instance's y scale. |
| Private | scaleZ | Pointer to float representing instance's z scale. |

###Methods###
| Access | Name | Description |
|:------------- |:--------------|:-----------------------|
| Public | addChild(SceneGraphNode* child) | Adds child to the children vector. |
| Public | initializeVertexBuffer() | Set's the m_VertexBuffer to a new ID3D11Buffer based on the size of the models vertex buffer. |
| Public | initializePosition() | Sets all position floats to new float. |
| Public | initializeRotation() | Sets all rotation floats to new float. |
| Public | initializeScale() | Sets all scale floats to new float. |
| Public | render() | Render's the object the [SceneGraphNode](https://github.com/TheGameDevelopmentClub/EmawEngine/wiki/SceneGraphNode) represents. |
| Public | resetTransformation() | Resets m_Transformation so all its transformation matrix is just the identity matrix. |
| Public | rotateX(float angle) | Rotates m_Transform's x rotation matrix by the angle in degrees. |
| Public | rotateY(float angle) | Rotates m_Transform's y rotation matrix by the angle in degrees. |
| Public | rotateZ(float angle) | Rotates m_Transform's z rotation matrix by the angle in degrees. |
| Public | scale(float sx, float sy, float sz) | Scales m_Transform's scale matrix by sx, sy, sz. |
| Public | setGraphicsDeviceInterface(GraphicsDeviceInterface*) | Sets the gdi pointer to a GraphicsDeviceInterface. |
| Public | setPosition(float x, float y, float z) | Sets m_Transform's translation matrix to a translation by x, y, z.  |
| Public | setRotation(float rx, float ry, float rz) | Sets m_Transform's rotation matrices by rx, ry, rz. |
| Public | setScale(float sx, float sy, float sz) | Sets m_Transform's scale matrix to a scale matrix with sx, sy, sz. |
| Public | translate(float x, float y, float z) | Translates m_Transform's translation matrix by x, y, z. |
| Public | update(D3DXMATRIX* otherTransform) | Updates the [SceneGraphNode's](https://github.com/TheGameDevelopmentClub/EmawEngine/wiki/SceneGraphNode) Transform by applying the passed in transformation matrix |

###Remarks###
None.

See also:  
None.