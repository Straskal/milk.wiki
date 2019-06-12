milk is a very small, 2D game engine that is currently in development.

**Getting started**

To get milk up and running properly, a `res/main.lua` file needs to be present in milk's root directory.
the `main.lua` file runs game initialization and returns a **game loop callback table**.
```
-- game initialization goes here

local callbacks = {}
function callbacks.tick()
 -- game logic goes here
end
function callbacks.render()
 -- render calls go here
end
return callbacks
```

The heart and soul of every real time video game is it's **game loop**. Here is some pseudo code:
```
while (game_is_running) { -- a single iteration through this while loop is a 'game frame'
 handle_events()          -- handles any window events and updating the state of input devices
 run_game_logic()         -- runs any necessary game logic and updates the state of the game
 render()                 -- renders the updated game state to the screen
}
```
Here is some high level pseudo code of **milk's game loop**:
```
while (game_is_running) {
 handle_events()
 invoke_your_tick_callback()
 invoke_your_render_callback()
}
```