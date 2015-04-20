Singleton class that provides functionality for loading and unloading assets exactly once.

###Inheritance Hierarchy###
None

###Syntax###
    class AssetManager

###Constructors###
| Access | Name | Description |
|:------------- |:--------------|:-------|
| Private | AssetManager | Default constructor, initializes root file folder |
| Private | ~AssetManager | Default destructor |

###Properties###
| Access | Name | Description |
|:------------- |:--------------|:-------|
| Private Static | instance | The current singleton instance of the AssetManager |
| Private Static | instanceFlag | Flag denoting whether or not there is an instance of AssetManager |
| Private Static | graphicsDevice | Reference to the graphics device, sometimes needed to load an asset |

###Methods###
| Access | Name | Description |
|:------------- |:--------------|:-------|
| Public | getInstance | Returns the singleton instance of the AssetManager |
| Public | load | Checks for an asset (loads if not found) and then returns a pointer to it |
| Private | loadFont| Loads a font |
| Private | loadFromFile | Checks for a file and then loads an asset from it |
| Private | loadModel | Loads a model |
| Private | loadMusic | Loads music |
| Private | loadShader | Loads a shader |
| Private | loadSoundFX | Loads a sound effect |
| Private | loadTexture | Loads a texture |
| Private | loadVoxelMap | Loads a voxel map |
| Public | setGraphicsDevice | Sets the graphics device reference |
| Public | setRootFolder | Sets the root folder for the assets |
| Public | unload | Unloads an asset from memory |
| Private | unloadFont| Unloads a font |
| Private | unloadModel | Unloads a model |
| Private | unloadMusic | Unloads music |
| Private | unloadShader | Unloads a shader |
| Private | unloadSoundFX | Unloads a sound effect |
| Private | unloadTexture | Unloads a texture |
| Private | unloadVoxelMap | Unloads a voxel map | 

###Remarks###
This class does not seem to be widely used within the project yet, so many errors may yet be unknown.  Some errors can occur if there is no file or if the extension is wrong.

See also:  
[Resources](https://github.com/TheGameDevelopmentClub/EmawEngine/wiki/Resources)  
[Asset](https://github.com/TheGameDevelopmentClub/EmawEngine/wiki/Asset)