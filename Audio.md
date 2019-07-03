### Package
```lua
local audio = require("milk.audio")
```

\* Sound and music handles are reference counted and freed from memory once the reference count is equal to zero. The reference counting system relies on Lua's garbage collector.

\* Only one music instance can be playing at a time

\* Sound instances cannot be played multiple times simultaneously. Ex: If you want to play 3 simultaneous shoot sounds, you will need 3 instances.

\* Sound and music instances are very lightweight objects. Creating multiple instances of the same sound or music won’t actually load the resource multiple times.

\* milk supports wav, ogg vorbis and mp3

### Enums
#### Sample state
```lua
local states = audio.states

states.PLAYING
states.PAUSED
states.STOPPED
```

### Functions
#### Audio
```lua
-- creates and returns a new sound instance
local sound = audio.new_sound([string] sound_path)

-- creates and returns a new music instance
local music = audio.new_music([string] music_path)

-- Gets the master volume (0-1)
local master_volume = audio.get_master_volume()

-- Sets the master volume (0-1)
audio.set_master_volume([number] volume)
```

#### Sound
```lua
-- get sound's file path
local sound_path = tostring(sound)

-- play a sound
sound:play([optional number] fade_time_in_seconds)

-- loop a sound
sound:loop([optional number] fade_time_in_seconds)

-- pause a sound
sound:pause()

-- resume a paused sound
sound:resume()

-- stop a sound
sound:stop()

-- returns the state of the sound
local state = sound.get_state()

-- returns the sound's volume (0-1)
local volume = sound:get_volume()

-- sets the sound's volume (0-1)
sound:set_volume([number] value)
```

#### Music
```lua
-- get music's file path
local music_path = tostring(music)

-- play a music
music:play([optional number] fade_time_in_seconds)

-- loop a music
music:loop([optional number] fade_time_in_seconds)

-- pause a music
music:pause()

-- resume a paused music
music:resume()

-- stop a music
music:stop()

-- returns the state of the music
local state = music.get_state()

-- returns the music's volume (0-1)
local volume = music:get_volume()

-- sets the music's volume (0-1)
music:set_volume([number] value)
```