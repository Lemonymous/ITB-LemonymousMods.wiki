# Table of Contents

* [BoardEvents](#BoardEvents)
	* [onAcidCreated](#onAcidCreated)
	* [onAcidRemoved](#onAcidRemoved)
	* [onBuildingCreated](#onBuildingCreated)
	* [onBuildingDamaged](#onBuildingDamaged)
	* [onBuildingDestroyed](#onBuildingDestroyed)
	* [onBuildingRemoved](#onBuildingRemoved)
	* [onFireCreated](#onFireCreated)
	* [onFireRemoved](#onFireRemoved)
	* [onFrozenCreated](#onFrozenCreated)
	* [onFrozenRemoved](#onFrozenRemoved)
	* [onItemChanged](#onItemChanged)
	* [onItemCreated](#onItemCreated)
	* [onItemRemoved](#onItemRemoved)
	* [onLavaCreated](#onLavaCreated)
	* [onLavaRemoved](#onLavaRemoved)
	* [onShieldCreated](#onShieldCreated)
	* [onShieldRemoved](#onShieldRemoved)
	* [onSmokeCreated](#onSmokeCreated)
	* [onSmokeRemoved](#onSmokeRemoved)
	* [onTerrainChanged](#onTerrainChanged)
	* [onTileCracked](#onTileCracked)
	* [onTileDamaged](#onTileDamaged)
	* [onTileHealthChanged](#onTileHealthChanged)
	* [onTileHighlighted](#onTileHighlighted)
	* [onTileMaxHealthChanged](#onTileMaxHealthChanged)
	* [onTileUncracked](#onTileUncracked)
	* [onTileUnhighlighted](#onTileUnhighlighted)
	* [onUniqueBuildingDestroyed](#onUniqueBuildingDestroyed)
	* [onUniqueBuildingChanged](#onUniqueBuildingChanged)
	* [onUniqueBuildingCreated](#onUniqueBuildingCreated)
	* [onUniqueBuildingRemoved](#onUniqueBuildingRemoved)

&nbsp;

# `BoardEvents`

A module providing events related to changes on the game board.

A global variable of the same name (`BoardEvents`) will also be created, keeping track of versioning of this module.

&nbsp;

## `onAcidCreated`
Dispatched when acid is created on a tile.

Example:
```lua
local function handler(point)
	LOG("Acid created on tile " .. point:GetString())
end

BoardEvents.onAcidCreated:subscribe(handler)
```

&nbsp;

## `onAcidRemoved`
Dispatched when acid is removed from a tile.

Example:
```lua
local function handler(point)
	LOG("Acid removed from tile " .. point:GetString())
end

BoardEvents.onAcidRemoved:subscribe(handler)
```

&nbsp;

## `onBuildingCreated`
Dispatched when a building is created on a tile.

Example:
```lua
local function handler(point)
	LOG("Building created on tile " .. point:GetString())
end

BoardEvents.onBuildingCreated:subscribe(handler)
```

&nbsp;

## `onBuildingDamaged`
Dispatched when a building on a tile is damaged.

Example:
```lua
local function handler(point, damage)
	LOG("Building on tile " .. point:GetString() .. " damaged by " .. damage)
end

BoardEvents.onBuildingDamaged:subscribe(handler)
```

&nbsp;

## `onBuildingDestroyed`
Dispatched when a building on a tile is destroyed.

Example:
```lua
local function handler(point)
	LOG("Building destroyed on tile " .. point:GetString())
end

BoardEvents.onBuildingDestroyed:subscribe(handler)
```

&nbsp;

## `onBuildingRemoved`
Dispatched when a building is removed from a tile.

Example:
```lua
local function handler(point)
	LOG("Building removed from tile " .. point:GetString())
end

BoardEvents.onBuildingRemoved:subscribe(handler)
```

&nbsp;

## `onFireCreated`
Dispatched when fire is created on a tile.

Example:
```lua
local function handler(point)
	LOG("Fire created on tile " .. point:GetString())
end

BoardEvents.onFireCreated:subscribe(handler)
```

&nbsp;

## `onFireRemoved`
Dispatched when fire is removed from a tile.

Example:
```lua
local function handler(point)
	LOG("Fire removed from tile " .. point:GetString())
end

BoardEvents.onFireRemoved:subscribe(handler)
```

&nbsp;

## `onFrozenCreated`
Dispatched when freeze is created on a tile.

Example:
```lua
local function handler(point)
	LOG("Freeze created on tile " .. point:GetString())
end

BoardEvents.onFrozenCreated:subscribe(handler)
```

&nbsp;

## `onFrozenRemoved`
Dispatched when freeze is removed from a tile.

Example:
```lua
local function handler(point)
	LOG("Freeze removed from tile " .. point:GetString())
end

BoardEvents.onFrozenRemoved:subscribe(handler)
```

&nbsp;

## `onItemChanged`
Dispatched when an item on a tile changes.

Example:
```lua
local function handler(point, newItemName, oldItemName)
	LOG("Item on tile " .. point:GetString() .. " changed from " .. oldItemName .. " to " .. newItemName)
end

BoardEvents.onItemChanged:subscribe(handler)
```

&nbsp;

## `onItemCreated`
Dispatched when an item is created on a tile.

Example:
```lua
local function handler(point, itemName)
	LOG("Item " .. itemName .. " created on tile " .. point:GetString())
end

BoardEvents.onItemCreated:subscribe(handler)
```

&nbsp;

## `onItemRemoved`
Dispatched when an item is removed from a tile.

Example:
```lua
local function handler(point, itemName)
	LOG("Item " .. itemName .. " removed from tile " .. point:GetString())
end

BoardEvents.onItemRemoved:subscribe(handler)
```

&nbsp;

## `onLavaCreated`
Dispatched when lava is created on a tile.

Example:
```lua
local function handler(point)
	LOG("Lava created on tile " .. point:GetString())
end

BoardEvents.onLavaCreated:subscribe(handler)
```

&nbsp;

## `onLavaRemoved`
Dispatched when lava is removed from a tile.

Example:
```lua
local function handler(point)
	LOG("Lava removed from tile " .. point:GetString())
end

BoardEvents.onLavaRemoved:subscribe(handler)
```

&nbsp;

## `onShieldCreated`
Dispatched when a shield is created on a tile.

Example:
```lua
local function handler(point)
	LOG("Shield created on tile " .. point:GetString())
end

BoardEvents.onShieldCreated:subscribe(handler)
```

&nbsp;

## `onShieldRemoved`
Dispatched when a shield is removed from a tile.

Example:
```lua
local function handler(point)
	LOG("Shield removed from tile " .. point:GetString())
end

BoardEvents.onShieldRemoved:subscribe(handler)
```

&nbsp;

## `onSmokeCreated`
Dispatched when smoke is created on a tile.

Example:
```lua
local function handler(point)
	LOG("Smoke created on tile " .. point:GetString())
end

BoardEvents.onSmokeCreated:subscribe(handler)
```

&nbsp;

## `onSmokeRemoved`
Dispatched when smoke is removed from a tile.

Example:
```lua
local function handler(point)
	LOG("Smoke removed from tile " .. point:GetString())
end

BoardEvents.onSmokeRemoved:subscribe(handler)
```

&nbsp;

## `onTerrainChanged`
Dispatched when the terrain on a tile changes.

Example:
```lua
local function handler(point, newTerrain, oldTerrain)
	LOG("Terrain on tile " .. point:GetString() .. " changed from " .. oldTerrain .. " to " .. newTerrain)
end

BoardEvents.onTerrainChanged:subscribe(handler)
```

&nbsp;

## `onTileCracked`
Dispatched when a crackable tile becomes cracked.

Example:
```lua
local function handler(point)
	LOG("Tile cracked on tile " .. point:GetString())
end

BoardEvents.onTileCracked:subscribe(handler)
```

&nbsp;

## `onTileDamaged`
Dispatched when a tile is damaged.

Example:
```lua
local function handler(point, damage)
	LOG("Tile " .. point:GetString() .. " damaged by " .. damage)
end

BoardEvents.onTileDamaged:subscribe(handler)
```

&nbsp;

## `onTileHealthChanged`
Dispatched when the health of a tile changes.

Example:
```lua
local function handler(point, oldHealth, newHealth)
	LOG("Health of tile " .. point:GetString() .. " changed from " .. oldHealth .. " to " .. newHealth)
end

BoardEvents.onTileHealthChanged:subscribe(handler)
```

&nbsp;

## `onTileHighlighted`
Dispatched when a tile is highlighted.

Example:
```lua
local function handler(point)
	LOG("Tile " .. point:GetString() .. " highlighted")
end

BoardEvents.onTileHighlighted:subscribe(handler)
```

&nbsp;

## `onTileMaxHealthChanged`
Dispatched when the maximum health of a tile changes.

Example:
```lua
local function handler(point, oldMaxHealth, newMaxHealth)
	LOG("Max health of tile " .. point:GetString() .. " changed from " .. oldMaxHealth .. " to " .. newMaxHealth)
end

BoardEvents.onTileMaxHealthChanged:subscribe(handler)
```

&nbsp;

## `onTileUncracked`
Dispatched when a crackable cracked tile is restored to its original state.

Example:
```lua
local function handler(point)
	LOG("Tile uncracked at position: " .. point:GetString())
end

BoardEvents.onTileUncracked:subscribe(handler)
```

&nbsp;

## `onTileUnhighlighted`
Dispatched when a tile is unhighlighted.

Example:
```lua
local function handler(point)
	LOG("Tile " .. point:GetString() .. " unhighlighted")
end

BoardEvents.onTileUnhighlighted:subscribe(handler)
```

&nbsp;

## `onUniqueBuildingDestroyed`
Dispatched when a unique building on a tile is destroyed.

Example:
```lua
local function handler(point, uniqueBuildingName)
	LOG("Unique building " .. uniqueBuildingName .. " destroyed on tile " .. point:GetString())
end

BoardEvents.onUniqueBuildingDestroyed:subscribe(handler)
```

&nbsp;

## `onUniqueBuildingChanged`
Dispatched when the unique building on a tile changes.

Example:
```lua
local function handler(point, newUniqueBuildingName, oldUniqueBuildingName)
	LOG("Unique building on tile " .. point:GetString() .. " changed from " .. oldUniqueBuildingName .. " to " .. newUniqueBuildingName)
end

BoardEvents.onUniqueBuildingChanged:subscribe(handler)
```

&nbsp;

## `onUniqueBuildingCreated`
Dispatched when a unique building is created on a tile.

Example:
```lua
local function handler(point, uniqueBuildingName)
	LOG("Unique building " .. uniqueBuildingName .. " created on tile " .. point:GetString())
end

BoardEvents.onUniqueBuildingCreated:subscribe(handler)
```

&nbsp;

## `onUniqueBuildingRemoved`
Dispatched when a unique building is removed from a tile.

Example:
```lua
local function handler(point, uniqueBuildingName)
	LOG("Unique building " .. uniqueBuildingName .. " removed from tile " .. point:GetString())
end

BoardEvents.onUniqueBuildingRemoved:subscribe(handler)
```
