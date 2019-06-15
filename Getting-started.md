## Prerequisites
Users should be familiar with Lua, an industry standard embedded scripting language that provides amazing documentation and is packed with a ton of cool features. Check it out at [http://www.lua.org/](http://www.lua.org/).

## Getting milk
Check out the [releases](https://github.com/Straskal/milk/releases) page for the latest version of milk, which is packaged as a zip file with it's main executable and dependencies.

## Hello milk

To get milk up and running properly, a `res/main.lua` file needs to be present in milk's root directory.
```
- game
-- milk.exe
-- res
--- main.lua
```

The `main.lua` file is responsible for game initialization logic and returning a **game loop callback table** to milk. 

```lua
local video = require("milk.video")
local input = require("milk.input")

-- game initialization logic
video.window.set_title("Hello milk")

-- store keys in a local variable for convenience
local keys = input.keyboard.keys

-- create the callback table
local callbacks = {}

-- game logic
function callbacks.tick()
 if input.keyboard.was_key_pressed(keys.SPACE) then
  print("Hello milk!") -- prints "Hello milk!" to the console
 end
 if input.keyboard.was_key_released(keys.ESCAPE) then
  video.window.close()
 end
end

-- render logic goes here. we'll get to this later :)
function callbacks.render()
end

-- return the callback table to milk
return callbacks
```

## Side quest: game loops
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