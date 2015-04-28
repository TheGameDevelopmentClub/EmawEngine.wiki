Resource manager for the the audio library. It loads and stores all the audio files in collections for later reuse. The manager is represented as an singleton.

###Properties###
| Type | Name | Description |
|:------------- |:--------------|:-------|
| map\<string, string\> | filenames |  |
| map<string, Sound*> | sounds |  |
| FMOD::System* | soundSystem |  |

###Methods###
| Access | Name | Description |
|:------------- |:--------------|:-------|
| Public | load(name, system) |  |
| Public | loadLoop(name, system) |  |
| Public | load3D(filename, name, position, system) |  |
| Public | load3DLoop(filename, name, position, system) |  |
| Public | add(name, filename) |  |
| Public | getCharactersActualPosition() |  |
| Public | getCharactersLastPosition() |  |
| Public | setSoundSystem(system) |  |