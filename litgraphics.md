# Litgraphics

The main module for creating graphics in litium.

## How graphics work

The render works by checking a table with other tables containg ids that represent an
ID for each color for each pixel of the image you are drawing.

Here an example of sprite:

```lua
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
```

that transforms in :

![litlogo](https://user-images.githubusercontent.com/74114256/210895745-6bf7f985-004b-41a9-ad4f-f1e776e52a1f.png)


# API Functions

## litgraphics.newSprite()

Create a new sprite on X and Y coordinates and size.

Usage :

```lua
litiumapi.litgraphics.newSprite(sprite, x, y, size)
```

| Parameters  | Usage  |
| ------------ | ------------ |
| `Table`: sprite | the sprite table, required to draw |
| `number`: x | X coordinate |
| `number`: y | Y coordinate |
| `number`: size | the sprite size |

example :

```lua
function _init()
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
end

function _render()
    -- create a sprite at 90x 90y with size of 4 pixels for each pixel
    litiumapi.litgraphics.newSprite(litlogo, 90, 90, 4)
end
```

## litgraphics.rect()

Create a new rectangle.

Usage:

```lua
litiumapi.litgraphics.rect(filltype, x, y, w, h, colorid)
```

| Parameters  | Usage  |
| ------------ | ------------ |
| `string`: filltype | the way rect is draw, can be "fill" or "line" |
| `number`: x | X coordinate |
| `number`: y | Y coordinate |
| `number`: w | the width of the rectangle |
| `number`: h | the width of the rectangle |
| `number`: colorid | color id based on color table |

example :

```lua
function _render()
    -- create a full rectangle with 32x32 on 90 90 with color 4 (red)
    litiumapi.litgraphics.rect("fill", 90, 90, 32, 32, 4)

    -- create a wireframe with 32x32 on 90 90 with color 4 (red)
    litiumapi.litgraphics.rect("line", 90, 90, 32, 32, 4)
end
```

## litgraphics.backgroundColor()

Set the background color based in a ID of a color table.

```lua
litiumapi.litgraphics.backgroundColor(colorid)
```

| Parameters  | Usage  |
| ------------ | ------------ |
| `number`: colorid | color id based on color table |

example :

```lua
function _render()
    -- set background color to 4 (red)
    litiumapi.litgraphics.backgroundColor(4)
end
```

## litgraphics.newText()

Create a new text.

```lua
litiumapi.litgraphics.newText(text, x, y, size, textcolor, backgroundcolor)
```

| Parameters  | Usage  |
| ------------ | ------------ |
| `string`: text | The main string you want display |
| `number`: x | X coordinate |
| `number`: y | Y coordinate |
| `number`: size | pixel size |
| `number`: textcolor | text color id based on color table |
| `number`: backgroundcolor | background color id based on color table |

example :

```lua
function _render()
    -- create a new text at 90 x and 90 y with size at 4 and text color 3 (white) and background color as 1 (transparent)
    litiumapi.litgraphics.newText("This is a text", 90, 90, 4, 3, 1)
end
```

## litgraphics.windowWidth() **[DEPRECATED]**

return the window width

```lua
litiumapi.litgraphics.windowWidth()
```

```lua
function _init()
    -- return the window width
    litiumapi.litgraphics.windowWidth()
end
```

## litgraphics.windowHeight() **[DEPRECATED]**

return the window width

```lua
litiumapi.litgraphics.windowHeight()
```

```lua
function _init()
    -- return the window height
    litiumapi.litgraphics.windowHeight()
end
```

## litgraphics.getWindowSize() **[added in 0.2.1]**

return the window width and height

```lua
litiumapi.litgraphics.getWindowSize()
```iumapi.litgraphics.getWindowSize()
```

```lua
function _init()
    -- return the window width and height
    litiumapi.litgraphics.getWindowSize()
end
```

## litgraphics.loadSpriteFile()

return loaded content from a .spr file

```lua
litiumapi.litgraphics.loadSpriteFile(filename)
```

| Parameters  | Usage  |
| ------------ | ------------ |
| `string`: filename | The main string you want display |

| Return |
| ------------ |
| `Table`: sprite |


Example :

```lua
function _init()
    litlogo = litiumapi.litgraphics.loadSpriteFile("litlogo")
end

function _render()
    litiumapi.litgraphics.newSprite(litlogo, 90, 90, 4)
end
```
