Singleton class that handles Windows messages and exposes the Keyboard and Mouse states.

###Inheritance Hierarchy###
None

###Syntax###
    InputManager* inputManager = InputManager::getInstance();

###Constructors###
| Access | Name | Description |
|:------------- |:--------------|:-------|
| Private      | InputManager() | Private singleton constructor |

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
| Public | registerWindow(HWND hWnd) | desc |
| Public | handleKeyDownMessage(WPARAM wParam) | desc |
| Public | handleKeyUpMessage(WPARAM wParam) | desc |
| Public | handleMouseDownMessage(WPARAM wParam, int id) | desc |
| Public | handleMouseUpMessage(WPARAM wParam, int id) | desc |
| Public | handleMouseMoveMessage(LPARAM lParam) | desc |
| Public | mouseButtonDown(int button) | desc |
| Public | mouseButtonClicked(int button) | desc |
| Public | mouseButtonReleased(int button) | desc |
| Public | keyDown(Key k) | desc |
| Public | keyPressed(Key k) | desc |
| Public | keyReleased(Key k) | desc |
| Public | getMousePos() | desc |
| Public | getMouseScreenPos() | desc |
| Public | getMouseDelta() | desc |
| Public | update() | desc |
| Public | lockMouse() | desc |
| Public | unlockMouse()| desc |
