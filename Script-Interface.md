This page documents the interface—registered by the `game_engine` class—between the engine and the scripts. All of the below functions and methods are only accessible within the scripts, and not within the C++ engine code.


# Object Types
These are the types of objects that can be created in Computer Wars' scripts.


## `joystick_axis`
This type represents a joystick axis and its direction of input.
### Declaration
```
class joystick_axis {
    uint axis;
    int direction;
}
```
### Members
* `axis` - The ID representing the joystick axis in particular. This is an [`sf::Joystick::Axis`](https://www.sfml-dev.org/documentation/2.5.1/classsf_1_1Joystick.php#a48db337092c2e263774f94de6d50baa7) value. If too large of an ID is given, via this object, into a function, it will be lowered down to the maximum possible value and a warning will be logged.
* `direction` - Represents the direction that this joystick axis is to be pressed in. A positive value represents in the positive direction (including `0`), a negative value represents in the negative direction.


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


## `getFullscreen()`
This function retrieves the current fullscreen renderer setting.
### Declaration
```
bool getFullscreen()
```
### Returns
The current fullscreen setting.


## `getJoystickAxisThreshold()`
This function retrieves the axis threshold assigned to the joystick.
### Declaration
```
float getJoystickAxisThreshold()
```
### Returns
The current joystick axis threshold.


## `getJoystickID()`
This function retrieves the ID of the joystick the game is using to gather joystick input.
### Declaration
```
uint getJoystickID()
```
### Returns
The ID of the joystick currently being used. This does not necessarily mean that the joystick with that ID is still connected, however.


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


## `getVSync()`
This function retrieves the current v-sync renderer setting.
### Declaration
```
bool getVSync()
```
### Returns
The current v-sync setting.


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


## `loadRendererConfig()`
This function rereads the renderer JSON script and overwrites all renderer configurations with the contents of the JSON script. It also reopens the render window.
### Declaration
```
void loadRendererConfig()
```


## `loadSoundConfig()`
This function rereads the sound JSON script and overwrites all sound configurations with the contents of the JSON script.
### Declaration
```
void loadSoundConfig()
```


## `loadUIConfig()`
This function rereads the user input JSON script and overwrites all user input configurations with the contents of the JSON script.
### Declaration
```
void loadUIConfig()
```


## `saveMusicConfig()`
This function saves the current music configurations to the music JSON script. This essentially means saving the music volume to the engine's settings.
### Declaration
```
void saveMusicConfig()
```


## `saveRendererConfig()`
This function saves the current renderer configurations to the renderer JSON script. This essentially means saving the fullscreen and v-sync settings to the engine's settings.
### Declaration
```
void saveRendererConfig()
```


## `saveSoundConfig()`
This function saves the current sound configurations to the sound JSON script. This essentially means saving the sound volume to the engine's settings.
### Declaration
```
void saveSoundConfig()
```


## `saveUIConfig()`
This function saves the current user input configurations to the user input JSON script.
### Declaration
```
void saveUIConfig()
```


## `setFullscreen()`
This function updates the fullscreen renderer setting. Note that this is only applied once `saveRendererConfig()` is called.
### Declaration
```
void setFullscreen(const bool)
```
### Parameters
1. `TRUE` if the render window is to be in fullscreen mode, `FALSE` if it is to be windowed mode.


## `setJoystickAxisThreshold()`
This function sets the joystick axis threshold. The axis threshold describes how "hard" any joystick axis must be pushed in order for the game to register it as being pushed.
### Declaration
```
void setJoystickAxisThreshold(float)
```
### Parameters
1. The new joystick axis threshold. The value must be between `5.0` and `95.0`. If under or over the bounds, it will be adjusted upwards or downwards to the bound accordingly, and a warning will be logged.


## `setJoystickID()`
This function sets the ID of the joystick the game is to use to gather joystick input.
### Declaration
```
void setJoystickID(uint)
```
### Parameters
1. The ID of the joystick to use. If the ID did not refer to a valid, connected joystick, the ID will be reverted to the ID assigned prior, and a warning will be logged.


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


## `setVSync()`
This function updates the v-sync renderer setting. Note that this is only applied once `saveRendererConfig()` is called.
### Declaration
```
void setVSync(const bool)
```
### Parameters
1. `TRUE` if v-sync is to be turned on, `FALSE` if it is to be turned off.


## `warn()`
This function writes a string to the log file as a warning, through the `game_engine` object.
### Declaration
```
void warn(const string& in)
```
### Parameters
1. The string to write to the log file.