Brief description of the class.

###Syntax###
    public class WindowSize

###Constructors###
| Access | Name | Description |
|:------------- |:--------------|:-------|
| Public | WindowSize | Public constructor. Sets defaults for the screen resolution and windowed state. |
| Public | ~WindowSize | Default destructor. |

###Properties###
| Access | Type | Name | Description |
|:------------- |:-------|:--------------|:-------|
| Private | int | height | vertical height of game window in pixels |
| Private Static Const | int[] | hResolution | holds heights of supported resolutions |
| Global | enum | RES | enum holding names for supported resolutions |
| Private | RES | resolution | property holding the current window resolution |
| Private | int | width | horizontal width of game window in pixels |
| Private | BOOL | windowed | BOOL describing if the the game window is in windowed or fullscreen mode |
| Private Static Const | int[] | wResolution | holds widths of supported resolutions |

###Methods###
| Access | Return Type | Name | Description |
|:------------- |:-------|:--------------|:-------|
| private | void | forceSize(RES resolution) | changes the object's fields when needed |
| public | int | getHeight() | getter function for the window height in pixels |
| public | RES | getResolution() | getter function for the window resolution in terms of enum RES |
| public | int | getWidth() | getter function for the window width in pixels |
| public | BOOL | getWindowed() | getter function for the windowed state of the window |
| public | void | setSize(HWND hWnd, GraphicsDeviceInterface *gdi, RES resolution) | sets the window resolution |
| public | void | setWindowed(HWND hWnd, GraphicsDeviceInterface *gdi, BOOL windowed) | sets the window windowed state |

See also:  
[Graphics_Device_Interface](https://github.com/TheGameDevelopmentClub/EmawEngine/wiki/Graphics_Device_Interface)