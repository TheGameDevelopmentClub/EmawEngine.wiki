Keeps track of the current keyboard state, as well as the keyboard state from the last update call.  Can be used to determine key presses and releases as well as whether or not a key is down.

###Inheritance Hierarchy###
None

###Syntax###
    public ref class KeyState sealed

###Constructors###
| Access | Name | Description |
|:------------- |:--------------|:-------|
| Public | KeyState() | Default constructor |
| Public | ~KeyState() | Default Destructor |

###Properties###
| Access | Name | Description |
|:------------- |:--------------|:-------|
| Private | currentState | Pointer to a bool array representing the keys that are currently down. |
| Private | oldState | Pointer to a bool array representing the keys that were down last update call. |

###Methods###
| Access | Name | Description |
|:------------- |:--------------|:-------|
| Public | handleKeyDownMessage(WPARAM wParam) | desc |
| Public | handleKeyUpMessage(WPARAM wParam)| desc |
| Public | update() | desc |
| Public | keyDown(Key k) | desc |
| Public | keyPressed(Key k) | desc |
| Public | keyReleased(Key k) | desc |
 

###Remarks###
KeyState handles Windows Messages sent to it by the InputManager, and provides an interface to check KeyStates.

See also:  
[InputManager](https://github.com/TheGameDevelopmentClub/EmawEngine/wiki/InputManager)