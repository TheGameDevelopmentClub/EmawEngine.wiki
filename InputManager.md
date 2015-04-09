Singleton class that handles Windows messages and exposes the Keyboard and Mouse states.

###Inheritance Hierarchy###
None

###Syntax###
    InputManager* inputManager = InputManager::getInstance();

###Constructors###
| Access | Name | Description |
|:------------- |:--------------|:-------|
| Private | InputManager() | Private singleton constructor |
| Private | ~InputManager() | Default desctructor. |

###Properties###
| Access | Name | Description |
|:------------- |:--------------|:-------|
| Private Static | instanceFlag | Internal flag to represent whether or not InputManager has been instantiated. |
| Private Static | instance | Pointer to the current InputManager singleton object. |
| Private | _hWnd | Handle to the current window.  This needs to be set during initialization. |
| Private | _mouseState | Pointer to the current MouseState object. |
| private | _ketState | Pointer to the current KeyState object. |

###Methods###
| Access | Name | Description |
|:------------- |:--------------|:-------|
| Public Static | getInstance() | Gets the singleton instance of the InputManager. |
| Public | registerWindow(HWND hWnd) | Stores a reference to the current window. |
| Public | handleKeyDownMessage(WPARAM wParam) | Handles a windows key down message. |
| Public | handleKeyUpMessage(WPARAM wParam) | Handles a windows key up message. |
| Public | handleMouseDownMessage(WPARAM wParam, int id) | Handles a windows mouse down message. |
| Public | handleMouseUpMessage(WPARAM wParam, int id) | Handles a windows mouse up message. |
| Public | handleMouseMoveMessage(LPARAM lParam) | Handles a windows mouse up message. |
| Public | mouseButtonDown(int button) | Asks the mouse state if a given mouse button is down. |
| Public | mouseButtonClicked(int button) | Asks the mouse state if a given mouse button has been clicked since the last update call. |
| Public | mouseButtonReleased(int button) | Asks the mouse state if a give mouse state has been released since the last update call. |
| Public | keyDown(Key k) | Asks the key state if a given key is down. |
| Public | keyPressed(Key k) | Asks the key state if a given key has been pressed since the last update call. |
| Public | keyReleased(Key k) | Asks the key state if a given key has been released since the last update call. |
| Public | getMousePos() | Gets the current mouse position in client coordinates. |
| Public | getMouseScreenPos() | Gets the current mouse position in screen coordinates. |
| Public | getMouseDelta() | Gets the mouse delta since the last update call. |
| Public | update() | Updates the mouse and key states. |
| Public | lockMouse() | Locks the mouse to the center of the screen and hides the cursor. |
| Public | unlockMouse()| Unlocks the mosue from the center of the sreen and shows the cursor. |

###Remarks###
The input manager does not use any asynchronous calls to check key state, rather it handles windows messages to update it's own KeyState and MouseState objects.  In order for this to function properly, the window must be registered during initialization.

See also:  
[KeyState](https://github.com/TheGameDevelopmentClub/EmawEngine/wiki/KeyState)  
[MouseState](https://github.com/TheGameDevelopmentClub/EmawEngine/wiki/MouseState)