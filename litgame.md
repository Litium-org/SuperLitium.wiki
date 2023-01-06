# Litgame

The game development utilities

# API Functions

## litgame.quit()

Shutdown the Superlitium application.

Usage :

```lua
litiumapi.litgame.quit()
```

Example :

```lua
function _keydown(k, code)
    if k == "escape" then
    -- close the game when esc key is pressed
        litiumapi.litgame.quit()
    end
end
```

## Collision

## How objects work

A object is a table of values that correspond to an active.
Here an example of how to create a object (including sprites)

```lua
function _init()
    myObject = {
        x = 60,
        y = 20,
        w = 32,
        h = 32,
        size = 4,
        sprite = {
            litlogo = {
                {1,1,3,3,3,3,3,1,1},
                {1,3,6,6,4,14,14,3,1},
                {3,6,6,3,5,14,14,14,3},
                {3,6,6,3,5,5,14,14,3},
                {3,4,5,3,5,5,5,4,3},
                {3,16,16,3,5,5,10,10,3},
                {3,16,16,3,3,3,10,10,3},
                {1,3,16,16,4,10,10,3,1},
                {1,1,3,3,3,3,3,1,1},
            },
        }
    }
end

function _render()
    litiumapi.litgraphics.newSprite(myObject.sprite, myObject.x, myObject.y, myObject.size)
end
```

### litgame.collision.objectMeeting() **[Added on 0.1.5]**

Check collision of two objects

Usage :

```lua
if litiumapi.litgame.collision.objectMeeting(object1, object2) then
end
```

| Parameters | Usage |
|------------|-------|
| `Table`: object1 | The object you want test collision |
| `Table`: object2 | The second object you want test collision |

| Return |
|--------|
| `Boolean` : Object collides |

Example :

```lua
function _init()
    myObject = {
        x = 60,
        y = 20,
        w = 32,
        h = 32,
        size = 4,
        sprite = {
            litlogo = {
                {1,1,3,3,3,3,3,1,1},
                {1,3,6,6,4,14,14,3,1},
                {3,6,6,3,5,14,14,14,3},
                {3,6,6,3,5,5,14,14,3},
                {3,4,5,3,5,5,5,4,3},
                {3,16,16,3,5,5,10,10,3},
                {3,16,16,3,3,3,10,10,3},
                {1,3,16,16,4,10,10,3,1},
                {1,1,3,3,3,3,3,1,1},
            },
        }
    }

    myObject2 = {
        x = 60,
        y = 20,
        w = 32,
        h = 32,
        size = 4,
        sprite = {
            litlogo = {
                {1,1,3,3,3,3,3,1,1},
                {1,3,6,6,4,14,14,3,1},
                {3,6,6,3,5,14,14,14,3},
                {3,6,6,3,5,5,14,14,3},
                {3,4,5,3,5,5,5,4,3},
                {3,16,16,3,5,5,10,10,3},
                {3,16,16,3,3,3,10,10,3},
                {1,3,16,16,4,10,10,3,1},
                {1,1,3,3,3,3,3,1,1},
            },
        }
    }
end

function _render()
    litiumapi.litgraphics.newSprite(myObject.sprite, myObject.x, myObject.y, myObject.size)
    litiumapi.litgraphics.newSprite(myObject2.sprite, myObject2.x, myObject2.y, myObject2.size)
end

function _update()
    if litiumapi.litgame.collision.objectMeeting(myObject, myObject2) then
        print("collision!!!")
    end
end
```

### litgame.collision.rectMetting() **[Added on 0.1.5]**

Check collision of two rectangles

Usage :

```lua
if litiumapi.litgame.collision.rectMetting(rect1, rect2) then
end
```

| Parameters | Usage |
|------------|-------|
| `Table`: rect1 | The Rectangle you want test collision |
| `Table`: rect2 | The second Rectangle you want test collision |

| Return |
|--------|
| `Boolean` : Rectangle collides |

Example :

```lua
function _init()
    myObject = {
        x = 60,
        y = 20,
        w = 32,
        h = 32,
    }

    myObject2 = {
        x = 60,
        y = 20,
        w = 32,
        h = 32,
    }
end

function _render()
    litiumapi.litgraphics.rect("fill", myObject.sprite, myObject.x, myObject.y, myObject.w, myObject.h)
    litiumapi.litgraphics.rect("fill", myObject2.sprite, myObject2.x, myObject2.y, myObject2.w, myObject2.h)
end

function _update()
    if litiumapi.litgame.collision.rectMetting(myObject, myObject2) then
        print("collision!!!")
    end
end
```