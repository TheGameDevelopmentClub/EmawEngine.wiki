Base class for all Assets.

###Inheritance Hierarchy###
None

###Syntax###
    class Asset

###Constructors###
| Access | Name | Description |
|:------------- |:--------------|:-------|
| Public | Asset | Default constructor |
| Public | ~Asset | Default destructor |

###Properties###
| Access | Name | Description |
|:------------- |:--------------|:-------|
| None | | |

###Methods###
| Access | Name | Description |
|:------------- |:--------------|:-------|
| Public Virtual | load | Pure virtual function that is intended to provide loading functionality to an Asset |
| Public Virtual | unload | Pure virtual function that is intended to provide unloading functionality to an Asset |
 

###Remarks###
This class is meant to be the base class for all types of Assets.  As of now, it is implemented more like an interface.

See also:  
[Resources](https://github.com/TheGameDevelopmentClub/EmawEngine/wiki/Resources)  
[AssetManager](https://github.com/TheGameDevelopmentClub/EmawEngine/wiki/AssetManager)   
[Font](https://github.com/TheGameDevelopmentClub/EmawEngine/wiki/Font)   
[Model](https://github.com/TheGameDevelopmentClub/EmawEngine/wiki/Model)   
[Music](https://github.com/TheGameDevelopmentClub/EmawEngine/wiki/Music)   
[Shader](https://github.com/TheGameDevelopmentClub/EmawEngine/wiki/Shader)   
[Sound](https://github.com/TheGameDevelopmentClub/EmawEngine/wiki/Sound)   
[Texture](https://github.com/TheGameDevelopmentClub/EmawEngine/wiki/Texture)   