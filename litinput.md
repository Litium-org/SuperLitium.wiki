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

| Parameters  | Usage  |
| ------------ | ------------ |
| `string`: key | The key you want check is down |

[Check here to see the key constants](https://github.com/Litium-org/SuperLitium/wiki/keyconstants)

| Return |
|------------|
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

| Parameters  | Usage  |
| ------------ | ------------ |
| `number`: button | The mouse button you want check is down |

| Allowed buttons |
| ------------ |
| 1 |
| 2 |
| 3 |
| 4 |
| 5 |
| 6 |

| Return |
|------------|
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

| Return |
|------------|
| `number` : Mouse X |
| `number` : Mouse Y |

Example :

```lua

function _update(elapsed)
    local mousex, mousey = litiumapi.litinput.mouse.getMousePosition()
    print(mousex, mousey)
end
```
