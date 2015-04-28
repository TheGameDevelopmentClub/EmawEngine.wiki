AudioRenderer is the main class of the audio library. It provides access to almost all audio library features. All the features all provided through singleton of this class.

###Properties###
| Type | Name | Description |
|:------------- |:--------------|:-------|
| FMOD::System* | soundSystem | Audio sound system |
| FMOD::Channel* | musicChannel | Channel for playing music |
| FMOD::Channel* | SFXChannel | Channel for playing sound effects |

###Methods###
| Access | Name | Description |
|:------------- |:--------------|:-------|
| Public | load(name, audioManager) | Loading of music |
| Public | loadAndPlayMusic(name, audioManager) | Loading and playing of music |
| Public | playMusic(music) | Playing music |
| Public | pauseMusic() | Pausing/Unpausing of music |
| Public | muteMusic() | Muting/Unmuting of music |
| Public | stopMusic() | Stopping of music |
| Public | musicVolumeUp() | Turns the volume up for music |
| Public | musicVolumeDown() | Turns the volume down for music |
| Public | musicVolumeChangeBy(amount) | Changes the volume of music by value |
| Public | musicVolumeReset() | Resets the volume of music to default |
| Public | loadAndPlaySFX(audioManager) | Loading and playing of sound effect |
| Public | playSFX(sfx) | Playing of sound effect |
| Public | muteSFX() | Muting/Unmuting of sound effects |
| Public | SFXVolumeUp() | Turns the volume up for sound effects |
| Public | SFXVolumeDown() | Turns the volume down for sound effects |
| Public | SFXVolumeChangeBy(amount) | Changes the volume of sound effects by value |
| Public | SFXVolumeReset() | Resets the volume of sound effects to default |
| Public | getNew3DChannel() | Returns new 3D Channel |
| Public | loadTDSFX(filename, name, position) | Loading of 3D sound effect |
| Public | playTDSFX(tdsfx, channel, position) | Playing of 3D sound effect |
| Public | setSoundSystem(audioManager) | Setting of sound system |
| Public | updateSystem() | Updating the sound system |
| Public | destroy() | Destroying of singleton instance |