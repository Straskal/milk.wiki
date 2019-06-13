milk is a very small, 2D game engine that is currently in development.

**Getting started**

To get milk up and running properly, a `res/main.lua` file needs to be present in milk's root directory.
the `main.lua` file runs game initialization and returns a **game loop callback table**.
```lua
local video = require("milk.video")

local texture = video.texture.new("player.png")
local position = { x = 0, y = 0 }

local callbacks = {}

function callbacks.tick()
 position.x = position.x + 10
end

function callbacks.render()
 video.renderer.draw(texture, position)
end

return callbacks
```

The heart and soul of every real time video game is it's **game loop**. Here is some pseudo code:
```lua
start_up()
-- a single iteration through this while loop is a 'game frame'
while (game_is_running) { 
 -- handles any window events and updating the state of input devices
 handle_events()       
 -- runs any necessary game logic and updates the state of the game  
 run_game_logic()
 -- renders the updated game state to the screen        
 render()                 
}
shut_down()
```
Here is some high level pseudo code of **milk's game loop**:
```lua
start_up()
while (game_is_running) {
 handle_events()
 invoke_your_tick_callback()
 invoke_your_render_callback()
}
shut_down()
```
