## About milk
milk is a small, Lua based 2D game engine written with the following goals in mind:
* _to remain simple_ - milk makes no assumptions of how you want to write your game. There is no _milk way_ of doing things, only your own.
* _to ease the process of learning game development_ - milk will have up to date documentation and tutorials for both milk and general game design patterns and methodologies.

milk is a _not_ a feature packed game engine. It doesn't have "out of the box" support for scene graphs, collision detection, pathfinding, etc. Instead, milk aims to provide a small, yet solid, API for the following:  

_strikethough = not yet developed_
* window management
* textures and drawing
* sound and music
* ~~mouse~~, keyboard and ~~gamepad~~

As milk is used internally, common features such as scene management, sprite sheet animation, tile maps, etc. will be developed and released as optional Lua modules followed by a tutorial on how they work under the hood.

## Inspiration
milk started off as a learning experience as I wanted to understand how games are written from scratch.

Come to find out, most game engines have a tendency to lock you into a certain way of building games by providing generic solutions to unique problems. They don't actually teach you about game development, only how to apply _their_ concepts and how to use their _bloated editors_. This doesn't mean that I absolutely despise Unity, Unreal or any other engine out there. I just think that someone making games should _understand how they work_. Not all games need to apply the [component pattern](https://gameprogrammingpatterns.com/component.html), or implement [scene graphs](https://en.wikipedia.org/wiki/Scene_graph). And this is exactly why milk will stay _simple_.

**Next:** [Getting Started](https://github.com/Straskal/milk/wiki/Getting-started)




