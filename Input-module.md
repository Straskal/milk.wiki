The input module provides support for **mouse**, **keyboard** and **gamepad**.
```lua 
local input = require("milk.input")
```

## Keyboard
```lua 
local keyboard = input.keyboard
```
#### Keys enum
```lua
local keys = keyboard.keys 

keys.A
keys.B
keys.C
keys.D
keys.E
keys.F
keys.G
keys.H
keys.I
keys.J
keys.K
keys.L
keys.M
keys.N
keys.O
keys.P
keys.Q
keys.R
keys.S
keys.T
keys.U
keys.V
keys.W
keys.X
keys.Y
keys.Z
keys.NUM1
keys.NUM2
keys.NUM3
keys.NUM4
keys.NUM5
keys.NUM6
keys.NUM7
keys.NUM8
keys.NUM9
keys.NUM0
keys.RETURN
keys.ESCAPE
keys.BACKSPACE
keys.TAB
keys.SPACE
keys.MINUS
keys.EQUALS
keys.LEFTBRACKET
keys.RIGHTBRACKET
keys.BACKSLASH
keys.SEMICOLON
keys.APOSTROPHE
keys.TILDE
keys.COMMA
keys.PERIOD
keys.SLASH
keys.CAPSLOCK
keys.F1
keys.F2
keys.F3
keys.F4
keys.F5
keys.F6
keys.F7
keys.F8
keys.F9
keys.F10
keys.F11
keys.F12
keys.DELETE
keys.RIGHT
keys.LEFT
keys.DOWN
keys.UP
keys.LCTRL
keys.LSHIFT
keys.LALT
keys.RCTRL
keys.RSHIFT
```
#### Functions
```lua
-- returns true if key is currently down
-- *good for continuous key presses (movement, repeat shooting)
local is_pressed = keyboard.is_key_pressed([key])

-- returns true if key is currently down and was not down last frame
-- *good for a one time key press (opening inventory, interacting with an NPC)
local was_pressed = keyboard.was_key_pressed([key]) 

-- returns true if key is not currently down but was last frame
-- *(shooting an arrow once a key is released)
local was_released = keyboard.was_key_released([key]) 

```