# Callbacks

Callbacks are special functions that will execute determined tasks.

All callbacks are only called in main thread.

## _init()

This function is called exactly once at the beginning of the game.

Example :

```lua
function _init()
    print("I only run at start")
end
```

## _render()

This function is called every frame, drawing all stuff on screen

Example :

```lua
function _render()
    litiumapi.litgraphics.rect("fill", 90, 90, 32, 32, 5)
end
```

## _update()

This function is called every frame, used to update the state of the game every frame.

Example :

```lua
function _init()
    x = 90
end

function _render()
    litiumapi.litgraphics.rect("fill", x, 90, 32, 32, 4)
end

function _update(elapsed)
    if litiumapi.litinput.keyboard.isKeyDown("left") then
        x = x - 2
    end

    if litiumapi.litinput.keyboard.isKeyDown("right") then
        x = x + 2
    end
end
```

## _keydown()

This function is called when a key is pressed.

Example :

```lua
function _keydown(k, code)
    -- prints the key and the key code
    print(k, code)
end
```

## _gamepaddown()



This function is called when a gamepad button is pressed.

Example :

```lua
function _gamepaddown(jstk, button)
    if joystick ~= nil then
    	print("callback running " .. button .. " pressed")
    end
end
```

`joystick` : A global variable that contains joystick & gamepad information