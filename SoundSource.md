SoundSource represent any object in the game world that can play the sound. It knows its position and sound, so it's able to play its sound into 3D channel based on its position.

###Constructors###
| Access | Name | Description |
|:------------- |:--------------|:-------|
| Public | SoundSource | name of object, name of sound file, position of object |
| Public | ~SoundSource | Default destructor |

###Properties###
| Access | Name | Description |
|:------------- |:--------------|:-------|
| None | | |

###Methods###
| Access | Name | Description |
|:------------- |:--------------|:-------|
| Public Virtual | load | Pure virtual function that is intended to provide loading functionality to an Asset |
| Public Virtual | unload | Pure virtual function that is intended to provide unloading functionality to an Asset |