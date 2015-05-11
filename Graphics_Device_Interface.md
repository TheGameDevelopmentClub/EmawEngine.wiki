Interfaces with the Graphics card.

###Inheritance Hierarchy###
None

###Syntax###
    public ref class InputManager sealed

###Constructors###
| Access | Name | Description |
|:------------- |:--------------|:-------|
| Private | GraphicsDeviceInterface() | Sets initial values for DX Buffers. |
| Private | ~GraphicsDeviceInterface() | Standard deconstructor. |

###Properties###
| Access | Name | Description |
|:------------- |:--------------|:-------|
| Public | m_Device | A pointer to the DirectX representation of the GPU. |
| Private | scd | The description of the GPU's swap chain. |
| Private | shdrs | Pointer to the ShaderAsset that holds the compiled shaders used by the GPU. |
| Private | m_Swapchain | Pointer to the GPU swap chain. |
| Private | m_Context | Pointer to the GPU device context. |
| Private | m_BackBuffer | Pointer to the buffer used for rendering the scene. |
| Private | m_VertBuffer | Pointer to the buffer holding the vertices passed to the GPU. |
| Private | m_DepthStencilView | Pointer to the depth stencil view. |
| Private | m_DepthStencilState | Pointer to the depth stencil state. |
| Private | m_DepthStencilBuffer | Pointer to the depth stencil buffer. |
| Private | m_VertexShader | Not actually the vertex shader.  Points to a VertexShader class object. |
| Private | m_SceneGraphRoot | Pointer to the GameNode class object that acts as the root of the scene graph. |
| Private | m_Camera | Pointer to the Camera class object that acts as the "viewport" for the scene. |
| Private | m_projMatrix | The projection matrix that gives the scene perspective. (as opposed to an orthographic view) |

###Methods###
| Access | Name | Description |
|:------------- |:--------------|:-------|
| Public | Initialize(HWND hWnd, WindowSize* wind) | Takes in the handle to the window that's being drawn to along with window size information.  Sets the initial state of the graphics_device_interface. |
| Public | SetSceneGraphRoot(GameNode* root) | Points m_SceneGraphRoot to the GameNode to be used as the root of the scene graph. |
| Public | SetCamera(Camera* camera) | Points m_Camera to the camera object to be used as the viewport for the scene. |
| Public | Shutdown() | Releases all all resources held by the GraphicsDeviceInterface. |
| Public | NextFrame() | Prepares the next frame to be rendered to screen. |
| Public | InitPipeline() | 'ought to be phased out. Loads the shaders onto the GPU. |
| Public | InitGraphics() | Literally does nothing. I should delete this. Won't, but should. |
| Public | Update(ID3D11Buffer* vertexBuffer, std::vector<VERTEX>* vertices) | Updates the vertex buffer when rendering models. |
| Public | Update(ID3D11Buffer* vertexBuffer, VERTEX* vertices, int size) | Updates the vertex buffer when rendering voxels. |
| Public | VertexPipeline(ID3D11Buffer* vertexBuffer, std::vector<VERTEX>* vertices, D3DXMATRIX* transform, ID3D11ShaderResourceView* texture) | Readies the GPU for rendering a model. |
| Public | VoxelPipeline(ID3D11Buffer* vertexBuffer, VERTEX* vertices, int size, D3DXMATRIX* transform, ID3D11ShaderResourceView* texture) | Readies the GPU for rendering a voxel chunk. |
| Public | CreateVertexBuffer(int numOfVerticies) | Creates a buffer to hold the given number of vertices and returns a pointer to that buffer. |
| Private | Render() | Renders the next frame. |
| Private | RenderModel(ID3D11Buffer* vertexBuffer) | Sets the vertexbuffer to be read from when drawing and the primitive topology to be used when rendering a model. |
| Public | RenderVoxel(ID3D11Buffer* vertexBuffer) | Sets the vertexbuffer to be read from when drawing and the primitive topology to be used when rendering a voxel chunk. |
| Public | RenderShader() | Sets the Vertex and Pixel shaders to be used by the GPU.  Isn't used, should be deleted. |

###Remarks###
Everyone has tinkered with this to some extent or another, the naming conventions are all over the map.  There are a number of unused and obsolete functions.  This needs a rewrite at some point, probably when we actually get a proper rendering pipeline up and running that we can use for a full game.

See also:  
