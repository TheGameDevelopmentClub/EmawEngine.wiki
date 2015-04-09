Singleton class that handles Windows messages and exposes the Keyboard and Mouse states.

###Inheritance Hierarchy###
None

###Syntax###
    InputManager* inputManager = InputManager::getInstance();

###Constructors###
| Access | Name | Description |
| ------------- |:-------------:| -----:|
| Private      | InputManager() | Private singleton constructor |

###Properties###
| Access | Name | Description |
| ------------- |:-------------:| -----:|
| Private      | _hWnd | Handle to the current window.  This needs to be set during initialization. |
| Private Static | instanceFlag | Internal flag to represent whether or not InputManager has been instantiated. |
| Private Static | instance | Pointer to the current InputManager singleton object. |
| Private | _mouseState | Pointer to the current MouseState object. |
| private | _ketState | Pointer to the current KeyState object. |


