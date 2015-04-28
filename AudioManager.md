Resource manager for the the audio library. It loads and stores all the audio files in collections for later reuse. The manager is represented as an singleton.

###Properties###
| Type | Name | Description |
|:------------- |:--------------|:-------|
| map\<string, string\> | filenames | Mapping of names to filenames |
| map\<string, Sound*\> | sounds | Collection of loaded sounds |
| FMOD::System* | soundSystem | Audio sound system |

###Methods###
| Access | Name | Description |
|:------------- |:--------------|:-------|
| Public | load(name, system) | Loading of sound |
| Public | loadLoop(name, system) | Loading of sound with looping |
| Public | load3D(filename, name, position, system) | Loading of 3D sound |
| Public | load3DLoop(filename, name, position, system) | Loading of 3D sound with looping |
| Public | add(name, filename) | Adding of filename to map |
| Public | getCharactersActualPosition() | Actual position of the player |
| Public | getCharactersLastPosition() | Last position of the player |
| Public | setSoundSystem(system) | Saving the sound system |