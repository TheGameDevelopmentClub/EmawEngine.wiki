AudioRenderer is the main class of the audio library. It provides access to almost all audio library features.

###Properties###
| Type | Name | Description |
|:------------- |:--------------|:-------|
| FMOD::System* | soundSystem | Audio sound system |
| FMOD::Channel* | musicChannel | Channel for playing music |
| FMOD::Channel* | SFXChannel | Channel for playing sound effects |

###Methods###
| Access | Name | Description |
|:------------- |:--------------|:-------|
| Public | load(name, audioManager) |  |
| Public | loadAndPlayMusic(name, audioManager) |  |
| Public | playMusic(music) |  |
| Public | pauseMusic() |  |
| Public | muteMusic() |  |
| Public | stopMusic() |  |
| Public | musicVolumeUp() |  |
| Public | musicVolumeDown() |  |
| Public | musicVolumeChangeBy(amount) |  |
| Public | musicVolumeReset() |  |
| Public | loadAndPlaySFX(audioManager) |  |
| Public | playSFX(sfx) |  |
| Public | muteSFX() |  |
| Public | SFXVolumeUp() |  |
| Public | SFXVolumeDown() |  |
| Public | SFXVolumeChangeBy(amount) |  |
| Public | SFXVolumeReset() |  |
| Public | getNew3DChannel() |  |
| Public | loadTDSFX(filename, name, position) |  |
| Public | playTDSFX(tdsfx, channel, position) |  |
| Public | setSoundSystem(audioManager) |  |
| Public | updateSystem() |  |
| Public | destroy() |  |