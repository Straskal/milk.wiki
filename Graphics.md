### Package
```lua
local graphics = require("milk.graphics")
```

\* Image handles are reference counted and freed from memory once the reference count is equal to zero. The reference counting system relies on Lua's garbage collector.

\* milk supports bmp, jpg and png

\* Image instances are very lightweight objects. Creating an instance of the same image won’t actually load the image file multiple times.

### Functions
#### Graphics
```lua
-- creates a new image
local image = graphics.new_image([string] file_path)

-- gets the game's virtual resolution
local resw, resh = graphics.get_virtual_resolution()

-- sets the game's virtual resolution
graphics.set_virtual_resolution([int] w, [int] h)

-- sets the draw color of all subsequent draw calls.
-- color values range from 0-1
graphics.set_draw_color([number] r, [number] g, [number] b, [number] a)

-- draws a rectangle outline
graphics.draw_rect([number] x, [number] y, [number] w, [number] h)

-- draws a filled rectangle
graphics.draw_filled_rect([number] x, [number] y, [number] w, [number] h)

-- draws an image to the screen at the given position
graphics.draw(image, [number] x, [number] y)

-- draws a portion of the image to the screen at a given position whilst doing extra cool stuff
-- [number] x, y: position
-- [int] srcx, srcy, srcw, srch: source rectangle representing the portion of texture to draw
-- [number] scx: scale the image horizontally - negative value will flip the image
-- [number] scy: scale the image vertically - negative value will flip the image
-- [number] angle: the angle in which to draw the image
graphics.drawx(image, x, y, srcx, srcy, srcw, srch, scx, scy, angle)
```

#### Image
```lua
-- get image's filepath
local image_path = tostring(image)

-- returns the width and height of the image instance
local w, h = image:get_size()
```