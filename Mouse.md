#### Package
```lua
local mouse = require("milk.mouse")
```
#### Buttons
```lua
local buttons = mouse.buttons

buttons.LEFT
buttons.MIDDLE
buttons.RIGHT
```

#### Functions
```lua
-- returns true if button is currently down
local is_down = is_button_down([button] button)

-- returns true if button is pressed
local is_pressed = is_button_pressed([button] button)

-- returns true if button is released
local is_released = is_button_released([button] button)

-- returns zero for no scroll, positive value for scroll up or negative for scroll down
local scroll = mouse.get_scroll()

-- returns the mouse's coordinates relative to the window (affected by virtual resolution)
local x, y = mouse.get_position()
```