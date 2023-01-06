# Litaudio **[Added on 0.2.0]**

The main module to create sounds in litium

## How Audio works

The audio works by reading a table that contains valus.
Those values tell the sound driver how to create tones
based on frequency, wave lenght, type and wait time.

Example :

```lua
local song = {
    -- generate a tone  with frequency of 300
    -- wave lenght of 3
    -- wave type of square
    -- wait 12 miliseconds to play next note
    {300, 3, "square", 12}
}
```

# API Functions

## litaudio.newSource() **[Added on 0.2.0]**

create a new sound source but don't play it

Usage : 

```lua
litiumapi.litaudio.newSource(sourceName, songData)
```

| Parameters | Usage |
|----------|----------|
| `String`: sourceName | The name of your sound source |
| `Table`: songData | The table that contains a valid song values |

Example :

```lua
function _init()
    local song = {
        {300, 3, "square", 12}
        {600, 3, "square", 12}
        {200, 3, "square", 12}
        {300, 3, "square", 12}
    }
    litiumapi.litaudio.newSource("mysong", song)
end
```

## litaudio.updateSource() **[Added on 0.2.0]**

update sound sources and play based on tag

Usage :

```lua
litiumapi.litaudio.updateSource(sourceName)
```

| Parameters | Usage |
|----------|----------|
| `String`: sourceName | The name of your sound source |

Example :

```lua
function _init()
    local song = {
        {300, 3, "square", 12}
        {600, 3, "square", 12}
        {200, 3, "square", 12}
        {300, 3, "square", 12}
    }
    litiumapi.litaudio.newSource("mysong", song)
end

function _update(elapsed)
    litiumapi.litaudio.updateSource("mysong")
end
```

## Control

### litaudio.control.play() **[Added on 0.2.0]**

Play a sound source based on it tag

Usage :

```lua
litiumapi.litaudio.control.play(tag)
```

### litaudio.control.stop() **[Added on 0.2.0]**

Stop a sound source based on it tag

Usage :

```lua
litiumapi.litaudio.control.stop(tag)
```

### litaudio.control.pause() **[Added on 0.2.0]**

Pause a sound source based on it tag

Usage :

```lua
litiumapi.litaudio.control.pause(tag)
```
