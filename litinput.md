# Litinput

Litium module for input control, provides controls for keyboard and mouse.
The API is divided in two subcategories

# API Functions

## Keyboard

### litinput.keyboard.isKeyDown()

This event will call while a key is down

Usage :

```lua
if litiumapi.litinput.keyboard.isKeyDown(key) then

end
```

| Parameters    | Usage                          |
| ------------- | ------------------------------ |
| `string`: key | The key you want check is down |

[Check here to see the key constants](https://github.com/Litium-org/SuperLitium/wiki/keyconstants)

| Return                     |
| -------------------------- |
| `Boolean` : Button is down |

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

## Mouse

### litinput.mouse.isButtonDown()

This event will run while a mouse button is down.

Usage :

```lua
if litiumapi.litinput.mouse.isButtonDown(button) then

end
```

| Parameters       | Usage                                   |
| ---------------- | --------------------------------------- |
| `number`: button | The mouse button you want check is down |

| Allowed buttons |
| --------------- |
| 1               |
| 2               |

| Return                     |
| -------------------------- |
| `Boolean` : Button pressed |

Example :

```lua
function _update(elapsed)
    if litiumapi.litinput.mouse.isButtonDown(1) then
        print("Button clicked")
    end
end
```

### litinput.mouse.getMousePosition()

This event will return the mouse position.

Usage :

```lua
local mousex, mousey = litiumapi.litinput.mouse.getMousePosition()
```

| Return             |
| ------------------ |
| `number` : Mouse X |
| `number` : Mouse Y |

Example :

```lua
function _update(elapsed)
    local mousex, mousey = litiumapi.litinput.mouse.getMousePosition()
    print(mousex, mousey)
end
```

## Gamepad

### litinput.gamepad.isButtonPressed()

Usage :

```lua
if litiumapi.litinput.gamepad.isButtonPressed(button) then
end
```

| Parameters | Usage              |
| ---------- | ------------------ |
| `string` button     | The gamepad button |

| Return                        |
| ----------------------------- |
| `Boolean` : Button is pressed |

| Buttons Alias |
| ------------- |
| a             |
| b             |
| x             |
| y             |
| dpleft        |
| dpup          |
| dpdown        |
| dpright       |
| leftshoulder  |
| rightshoulder |

**Example**

```lua
function _init()
	sprite = {
        x = 90,
        y = 90,
    }
end

function _render()
	litiumapi.litgraphics.rect("fill", sprite.x, sprite.y, 32, 32)
end

function update(elapsed)
    if litiumapi.litinput.gamepad.isButtonPressed("dpleft") then
		sprite.x = sprite.x + 5
    end
    if litiumapi.litinput.gamepad.isButtonPressed("dpright") then
		sprite.x = sprite.x - 5
    end
    if litiumapi.litinput.gamepad.isButtonPressed("dpup") then
		sprite.y = sprite.y - 5
    end
    if litiumapi.litinput.gamepad.isButtonPressed("dpdown") then
		sprite.y = sprite.y + 5
    end
end
```

### litinput.gamepad.vibrateGamepad()

Usage :

```lua
litiumapi.litinput.gamepad.vibrateGamepad(side, strength, duration)
```

| Parameters | Usage              |
| ---------- | ------------------ |
| `string` side     | The gamepad button |
| `number` strength     | The gamepad button |
| `number` duration     | The gamepad button |

| Return                        |
| ----------------------------- |
| `Boolean` : Vibration sucess |

| Allowed sides |
| ------------- |
| left |
| right |
| both |

**Example**

```lua
function _gamepaddown(jstk, button)
    if litiumapi.litinput.gamepad.isButtonPressed("a") then
        sucess = litinput.gamepad.vibrateGamepad("left", 0.4, 1)
    end
end
```
