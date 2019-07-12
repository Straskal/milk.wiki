#### Package
```lua
local window = require("milk.window")
```

### Functions
#### Window
```lua
-- returns window's title
local title = window.get_title()

-- sets the window's title
window.set_title([string] title)

-- sets the window's icon. (a 32x32 image is probably best)
window.set_icon([string] file_path)

-- returns the window's width and height
local w, h = window.get_size()

-- sets the window's width and height
window.set_size([int] w, [int] h)

-- returns true if the window is in fullscreen mode
local is_fullscreen = window.is_fullscreen()

-- toggles fullscreen mode
window.set_fullscreen([bool] toggle)

-- closes the window and the ends the application
window.close()

—- returns true if the user has requested to close the window. This should be used in order to break your game loop.
Local should_close = window.should_close()
```