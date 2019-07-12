## About milk
\* milk is still very early in development. As of right now, both milk and it's documentation are intended for internal use.

milk is a 2d game making library. It provides a small, solid Lua API for the following:
* window management
* textures and drawing
* sound and music
* time and time manipulation
* mouse, keyboard and ~~gamepad~~

milk is _not_ a game engine. It doesn't provide built-in support for game loops, scene graphs, physics, data structures, or even math. There are plenty of open source Lua libraries online that meet those needs, and any of them can be used with milk.

## Inspiration
milk started off as a learning experience as I wanted to understand how games are written from scratch.

Come to find out, most game engines have a tendency to lock you into a certain way of building games by providing generic solutions to unique problems. They don't actually teach you about game development, only how to apply _their_ concepts and how to use their _bloated editors_. This doesn't mean that I absolutely despise Unity, Unreal or any other engine out there. I just think that someone making games should _understand how they work_. Not all games need to apply the [component pattern](https://gameprogrammingpatterns.com/component.html), or implement [scene graphs](https://en.wikipedia.org/wiki/Scene_graph). And this is exactly why milk will stay _simple_.

As of right now, milk is built entirely up SDL2, SDL_image and SDL_mixer. In the future, I'd like to explore options like OpenGL and OpenAL.




