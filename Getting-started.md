## Prerequisites
- Users should be familiar with Lua, an industry standard embedded scripting language that provides amazing documentation and is packed with a ton of cool features. Check it out at [http://www.lua.org/](http://www.lua.org/).

- A Lua 5.3 interpreter.

If you want a __cool beans__ time developing a game, use Visual Studio Code. It has really great extensions for Lua development.

- `vscode-lua` linting and formatting
- `Lua Debug` a fast a responsive debugger
- `Lua` code snippets

milks repo has a boiler plate `.vscode/launch.json` file for setting up `Lua Debug`

## Getting milk
You can get the latest version of milk from the [releases](https://github.com/Straskal/milk/releases) page and example projects from the [here](https://github.com/Straskal/milk/tree/master/examples).

## Making a game
milk assumes that your game is completely written from scratch in Lua. milk does not provide a game loop, however, it does provide all of the necessary functions to make a game. See the API reference.

There is a main game loop script in milks repo. It runs both game logic and rendering at a fixed time step (60 fps).

#### Further reading on game loops
* [https://gameprogrammingpatterns.com/game-loop.html](https://gameprogrammingpatterns.com/game-loop.html)
* [https://dewitters.com/dewitters-gameloop/](https://dewitters.com/dewitters-gameloop/)

## Deploying a game
- You can make your main lua file into an executable program with [srlua](https://github.com/LuaDist/srlua)
- You can pre-compile all of your lua scripts into byte code using the `luac53.exe`that comes packaged with interpreters.
- Beforing pre-compiling scripts with byte code and turning your main lua file into an exe, you can combine and minify all of you scripts using [squish](https://github.com/LuaDist/squish)