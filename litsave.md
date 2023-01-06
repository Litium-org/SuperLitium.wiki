# Litsave

The main module to manipulate saves

## How save works

> To create a valid save, you need use the tables again.
> Create a table with all values you want save.
Example :

```lua
local mySave = {
    score = 90
}
```

> After that you can call a function to save it on the disk.

# API Functions

## litsave.saveData() **[Added on 0.1.5]** **[Modified on 0.1.8]**

Save the table.

Usage :

```lua
litiumapi.litsave.saveData(savename, dataTable)
```

| Parameters | Usage |
|------------|-------|
| `String`: saveName | The name of your save |
| `Table`: dataTable | The table you want save |

Example :

```lua
function _init()
    local mySave = {
        score = 128,
    }

    litiumapi.litsave.saveData("mySave", mySave)
end
```

## litsave.loadSavedata() **[Added on 0.1.5]** **[Modified on 0.1.8]**

Load the table.

Usage :

```lua
litiumapi.litsave.loadSavedata(saveName)
```

| Parameters | Usage |
|------------|-------|
| `String`: saveName | The name of your save (string) |

| Return |
|------------|
| `Table`: The save table |

Example :

```lua
function _init()
    local mySave = {}

    mySave = litiumapi.litsave.loadSavedata("mySave")
end
```

## litsave.isSaveExist() **[Added on 0.1.8]**

Load the table.

Usage :

```lua
if litiumapi.litsave.isSaveExist(saveName) then
end
```

| Parameters | Usage |
|------------|-------|
| `String`: saveName | The name of your save |

| Return |
|------------|
| `Boolean` : Save exist |

Example :

```lua
function _init()
    local mySave = {}

    -- only load save if it exist
    if litiumapi.litsave.isSaveExist(saveName) then
        mySave = litiumapi.litsave.isSaveExist("mySave")
    end
end
```