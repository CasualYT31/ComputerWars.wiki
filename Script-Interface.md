This page documents the interface between the engine and the scripts. All of the below functions and methods are only accessible within the scripts, and not within the C++ engine code.


# Global Functions
These are functions that can be called at any time within the scripts and are not associated with an object type.


## `error()`
This function writes a string to the log file as an error, through the `game_engine` object.
### Declaration
```
void error(const string& in)
```
### Parameters
1. The string to write to the log file.


## `getMusicVolume()`
This function retrieves the volume of the game's music.
### Declaration
```
float getMusicVolume()
```
### Returns
The current base volume for all music.


## `getSoundVolume()`
This function retrieves the volume of the game's sounds.
### Declaration
```
float getSoundVolume()
```
### Returns
The current base volume for all sounds.


## `info()`
This function writes a string to the log file, through the `game_engine` object.
### Declaration
```
void info(const string& in)
```
### Parameters
1. The string to write to the log file.


## `loadMusicConfig()`
This function rereads the music JSON script and overwrites all music configurations with the contents of the JSON script.
### Declaration
```
void loadMusicConfig()
```


## `loadSoundConfig()`
This function rereads the sound JSON script and overwrites all sound configurations with the contents of the JSON script.
### Declaration
```
void loadSoundConfig()
```


## `saveMusicConfig()`
This function saves the current music configurations to the music JSON script. This essentially means saving the music volume to the engine's settings.
### Declaration
```
void saveMusicConfig()
```


## `saveSoundConfig()`
This function saves the current sound configurations to the sound JSON script. This essentially means saving the sound volume to the engine's settings.
### Declaration
```
void saveSoundConfig()
```


## `setMusicVolume()`
This function updates the volume of the game's music.
### Declaration
```
void setMusicVolume(const float)
```
### Parameters
1. The new music volume. The value must be between `0.0` and `100.0`. If under or over the bounds, it will be adjusted upwards or downwards to the bound accordingly, and a warning will be logged.


## `setSoundVolume()`
This function updates the volume of the game's sound.
### Declaration
```
void setSoundVolume(const float)
```
### Parameters
1. The new sound volume. The value must be between `0.0` and `100.0`. If under or over the bounds, it will be adjusted upwards or downwards to the bound accordingly, and a warning will be logged.


## `warn()`
This function writes a string to the log file as a warning, through the `game_engine` object.
### Declaration
```
void warn(const string& in)
```
### Parameters
1. The string to write to the log file.