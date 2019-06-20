Many of milk's function parameters take lua tables representing structures such as vectors, rectangles and colors
```lua
-- typically used to represent positions, directions and velocity
local vector2 = { x = 0, y = 0 }

-- so many uses am i right
local rectangle = { x = 0, y = 0, w = 0, h = 0 }

-- r, b, g, a values range from 0-255
local color = { r = 0xFF, b = 0xFF, g = 0xFF, a = 0xFF }
```