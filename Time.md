#### Package
```lua
local time = require("milk.time")
```

### Functions
#### Time
```lua
-- returns the total time that the game has been running
local total_time = time.get_total()

-- returns the game's target fps (10-60)
local target_fps = time.get_target_fps()

-- sets the game's target fps (10-60)
time.set_target_fps([number] target)

-- get's the game's fps
local fps = time.get_fps()

-- returns the elapsed time since the last frame
local delta_time = time.get_delta()

-- returns the game's time scale (0-1)
local time_scale = time.get_scale()

-- sets the game's time scale (0-1)
time.set_scale([number] scale)
```