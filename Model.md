Loads in models from obj files. Each model owns its own texture.

###Inheritance Hierarchy###
Inherits from Asset

###Constructors###
| Access | Name | Description |
|:------------- |:--------------|:-------|
| Public | Model | Default constructor, does nothing |
| Public | Model | Takes a vertex buffer to initialize to |
| Public | ~Model | Default destructor, does nothing (use unload) |

###Properties###
| Access | Name | Description |
|:------------- |:--------------|:-------|
| Private | vertexBuffer | vector of vertices |
| Private | m_Texture | Pointer to Texture object |

###Methods###
| Access | Name | Description |
|:------------- |:--------------|:-------|
| Public | load | Takes a filename for an obj file (ex. "models/obj-models/cat.obj"); loads file into vertex buffer and returns NULL |
| Public | getData | Worthless method; required for Asset compliance |
| Public | unload | Clears vertex buffer |
| Public | getVertexBuffer | Returns vertex buffer |
| Public | LoadTexture | Takes a device and a texture filename (ex. "textures/cat-flipped.png"); loads texture into Model |
| Public | GetTexture | returns a pointer to an ID3D11ShaderResourceView which represents the texture |

###Remarks###
This class is unremarkable.