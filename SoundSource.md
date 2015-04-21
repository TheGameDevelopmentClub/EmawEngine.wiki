SoundSource represent any object in the game world that can play the sound. It knows its position and sound, so it's able to play its sound into 3D channel based on its position.

###Constructors###
| Access | Name | Description |
|:------------- |:--------------|:-------|
| Public | SoundSource | name of object, name of sound file, position of object |
| Public | ~SoundSource | Default destructor |

###Properties###
| Access | Name | Description |
|:------------- |:--------------|:-------|
| TDSFX* | sound | sound effect of the source of sound |
| FMOD::Channel* | channel | 3D channel for playing the sound |
| Position* | position | current position of the source of sound |

###Methods###
| Access | Name | Description |
|:------------- |:--------------|:-------|
| Public | playSound | Method for playing the sound |