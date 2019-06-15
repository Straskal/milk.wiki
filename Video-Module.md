The video module provides support for **window management**, **texture loading** and **rendering**.
```lua
local video = require("video")
```
## Window
```lua
local window = video.window
```
#### Functions
```lua
-- returns window's title
local title = window.get_title()

-- sets the window's title
window.set_title([string] title)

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
```

## Texture
Textures are reference counted and freed from memory once the reference count is equal to zero. The reference counting system relies on Lua's garbage collector.

\* You can completely control the lifetime of a texture by always keeping a reference to it, which opens up opportunities for creating your own texture manager.
```lua
local texture = video.texture
```
#### Functions
```lua
-- creates a new texture
local tex = texture.new([string] texture_path)

-- returns the width and height of the texture instance
local w, h = tex:get_size()
```

## Renderer
```lua
local renderer = video.renderer
```
#### Functions
```lua
-- sets the renderer's virtual resolution
renderer.set_resolution([int] w, [int] h)

-- draws a texture to the screen at the given position
renderer.draw([texture] tex, [vec2] position)

-- draws a portion of the texture to the screen at a given position
renderer.drawex([texture] tex, [vec2] position, [rect] source_rectangle)
```