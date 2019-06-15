## Prerequisites
Users should be familiar with Lua, an industry standard embedded scripting language that provides amazing documentation and is packed with a ton of cool features. Check it out at [http://www.lua.org/](http://www.lua.org/).

## Getting milk
Check out the [releases](https://github.com/Straskal/milk/releases) page for the latest version of milk, which is packaged as a zip file with it's main executable and dependencies.

### milk's main script

To get milk up and running properly, a `res/main.lua` file needs to be present in milk's root directory.
```
- game
-- milk.exe
-- res
--- main.lua
```

The `main.lua` file runs game initialization logic and returns a **game loop callback table**. 

Here is a simple example that just moves a texture to the right until its offscreen:
```lua
local video = require("milk.video")

-- game initialization logic
local texture = video.texture.new("player.png")
local position = { x = 0, y = 0 }

local callbacks = {}

-- game logic
function callbacks.tick()
 position.x = position.x + 1
end

-- render logic
function callbacks.render()
 video.renderer.draw(texture, position)
end

-- return the callback table to milk
return callbacks
```

### Game loops
The heart and soul of every real time video game is it's **game loop**. 

Here is some pseudo code:
```lua
game_start_up()

-- a single iteration through this while loop is a 'game frame'.
-- the amount of times that this loop can run per second is known as 'frames per second' or 'FPS'
while (game_is_running) { 
 -- handles any input events and updating the state of input devices
 -- because we are consuming input events from the user, this keeps the game loop from blocking the event loop
 handle_events()       

 -- runs any necessary game logic and updates the state of the game
 -- (updating positions, calculating paths, stepping animations forward, etc...)
 run_game_logic()

 -- renders the updated game state to the screen        
 render()                 
}

game_shut_down()
```
Here is some pseudo code of **milk's game loop**:
```lua
game_start_up()

while (game_is_running) {
 handle_events()
 invoke_your_tick_callback()
 invoke_your_render_callback()
}

game_shut_down()
```

### Further reading on game loops
* [https://gameprogrammingpatterns.com/game-loop.html](https://gameprogrammingpatterns.com/game-loop.html)
* [https://dewitters.com/dewitters-gameloop/](https://dewitters.com/dewitters-gameloop/)