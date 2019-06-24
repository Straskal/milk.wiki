#### Package
```lua
local audio = require("milk.audio")
```

\* Sounds and music are reference counted and freed from memory once the reference count is equal to zero. The reference counting system relies on Lua's garbage collector. You can completely control the lifetime of a sound or music by always keeping a reference to it.

\* milk supports wav, ogg vorbis and mp3

#### Functions
```lua
-- creates and returns a new sound
local sound = audio.new_sound([string] sound_path)

-- get sound's file path
local sound_path = sound:get_path()

-- get sound's reference count
local sound_ref_count = sound:get_ref_count()

-- play a sound
audio.play_sound(sound)

-- stop a sound
audio.stop_sound(sound)

-- creates and returns a new music
local music = audio.new_music([string] music_path)

-- get music's file path
local music_path = music:get_path()

-- get music's reference count
local music_ref_count = music:get_ref_count()

-- play music once with optional fade in
audio.play_music(music, [optional int] fade_in_time_in_seconds)

-- play music on a loop with optional fade in
audio.loop_music(music, [optional int] fade_in_time_in_seconds)

-- stop music with optional fade out
audio.stop_music([optional int] fade_out_time_in_seconds)
```