Keeps track of the current mouse state, as well as the mouse state from the last update call. Can be used to determine mouse presses and releases as well as mouse position and the change from the last update call.

###Inheritance Hierarchy###
None

###Syntax###
    public ref class MouseState sealed

###Constructors###
| Access | Name | Description |
|:------------- |:--------------|:-------|
| Public | MouseState() | Default Constructor |
| Public | ~MouseState() | Default Destructor |

###Properties###
| Access | Name | Description |
|:------------- |:--------------|:-------|
| Private | client | Mouse coordinates relative to the client in (x, y). |
| Private | currentState | Current state of the mouse buttons. |
| Private | oldState | State of the mouse buttons from the last update call. |
| Private | screen | Mouse coordinates relative to the screen in (x, y). |


###Methods###
| Access | Name | Description |
|:------------- |:--------------|:-------|
| Public | handleMouseDownMessage(WPARAM wParam, int button) | Handles a windows mouse down message and sets the appropriate flag to true. |
| Public | handleMouseUpMessage(WPARAM wParam, int button) | Handles a windows mouse up messages and sets the appropriate flag to false. |
| Public | handleMouseMoveMessage(LPARAM lParam, HWND hWnd) | Handles a windows mouse move message and stores the appropriate screen coordinates. |
| Public | update() | Copies the current state into the old state. |
| Public | mouseButtonDown(int button) | Returns true if the specified mouse button is down. |
| Public | mouseButtonClicked(int button) | Returns true if the mouse button was up last update call, and down the current update call. |
| Public | mouseButtonReleased(int button) | Returns true if the specified mouse button is up. |
| Public | getMousePos() | Gets the mouse position in client coordinates. |
| Public | getMouseScreenPos() | Gets the moue position in screen coordinates. |
 

###Remarks###
KeyState handles Windows Messages sent to it by the InputManager, and provides an interface to check the state of the mouse buttons.  Mouse position is also taken care of, and provides a way to check the delta in the mouse position between the last call and the current state.

See also:  
[InputManager](https://github.com/TheGameDevelopmentClub/EmawEngine/wiki/InputManager)