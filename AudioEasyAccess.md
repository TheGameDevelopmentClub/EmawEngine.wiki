AudioEasyAccess is a singleton that provides easy access to the features of the whole sounds library. It works as an interface to the real sound classes which are much more complicated.

###Access to singleton###
| Access | Name | Description |
|:------------- |:--------------|:-------|
| Public | getInstance() | Returns a pointer to the singleton instance |

###Methods###
| Access | Name | Description |
|:------------- |:--------------|:-------|
| Public | playMusic(string name, string filename) |  |
| Public | pauseMusic() |  |
| Public | muteMusic() |  |
| Public | stopMusic() |  |
| Public | musicVolumeUp() |  |
| Public | musicVolumeDown() |  |
| Public | playSFX(string name, string filename) |  |
| Public | muteSFX() |  |
| Public | SFXVolumeUp() |  |
| Public | SFXVolumeDown() |  |
| Public | getSoundSource(string name, string filename, float x, float y, float z) |  |