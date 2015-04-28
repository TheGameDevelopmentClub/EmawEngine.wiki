AudioEasyAccess is a singleton that provides easy access to the features of the whole sounds library. It works as an interface to the real sound classes which are much more complicated.

###Access to singleton###
| Access | Name | Description |
|:------------- |:--------------|:-------|
| Public | getInstance() | Returns a pointer to the singleton instance |

###Methods###
| Access | Name | Description |
|:------------- |:--------------|:-------|
| Public | playMusic(name, filename) | Loads and plays the music |
| Public | pauseMusic() | Pauses/unpauses the music |
| Public | muteMusic() | Mutes/unmutes the music |
| Public | stopMusic() | Stops the music |
| Public | musicVolumeUp() | Turns volume up for the music |
| Public | musicVolumeDown() | Turns volume down for the music |
| Public | playSFX(name, filename) | Loads and plays the sound effect |
| Public | muteSFX() | Mutes/unmutes sound effects |
| Public | SFXVolumeUp() | Turns volume up for sound effects |
| Public | SFXVolumeDown() | Turns volume down for sound effects |
| Public | getSoundSource(name, filename, x, y, z) | Loads a new [sound source](https://github.com/TheGameDevelopmentClub/EmawEngine/wiki/SoundSource) |