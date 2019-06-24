#### Package
```lua
local graphics = require("milk.graphics")
```

\* Textures are reference counted and freed from memory once the reference count is equal to zero. The reference counting system relies on Lua's garbage collector. You can completely control the lifetime of a texture by always keeping a reference to it.

\* milk supports bmp, jpg and png

#### Flip flags
```lua
local flip_flags = graphics.flip_flags

flip_flags.NO_FLIP
flip_flags.FLIP_X
flip_flags.FLIP_Y

-- flip flags can be or'd together
local flip = flip_flags.FLIP_X | flip_flags.FLIP_Y
```

#### Functions
```lua
-- creates a new texture
local texture = graphics.new_texture([string] texture_path)

-- get texture's filepath
local texture_path = texture:get_path()

-- get texture's reference count
local texture_ref_count = texture:get_ref_count()

-- returns the width and height of the texture instance
local w, h = texture:get_size()

-- sets the game's virtual resolution
graphics.set_virtual_resolution([int] w, [int] h)

-- sets the draw color of all subsequent draw calls.
-- color values range from 0-1
graphics.set_draw_color([number] r, [number] g, [number] b, [number] a)

-- draws a rectangle outline
graphics.draw_rect([number] x, [number] y, [number] w, [number] h)

-- draws a filled rectangle
graphics.draw_filled_rect([number] x, [number] y, [number] w, [number] h)

-- draws a texture to the screen at the given position
graphics.draw(texture, [number] x, [number] y, [optional flip_flags] flags)

-- draws a portion of the texture to the screen at a given position with flipping applied
-- [number] x, y: position
-- [int] sx, sy, sw, sh: source rectangle representing the portion of texture to draw
-- [number] scale: scale the texture
graphics.drawx(texture, x, y, sx, sy, sw, sh, scale, [optional] flags)
```