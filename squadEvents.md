# Table of Contents

* [SquadEvents](#SquadEvents)
* modApi.events
	* [onSquadEnteredGame](#onSquadEnteredGame)
	* [onSquadExitedGame](#onSquadExitedGame)

&nbsp;

# `SquadEvents`

A module adding squad related events to the mod loader's [modApi.events](https://github.com/kartoFlane/ITB-ModLoader/wiki/events).

A global variable of the same name (`SquadEvents`) will also be created, keeping track of versioning of this module.

&nbsp;

## `onSquadEnteredGame`

| Argument name | Type | Description |
|---------------|------|-------------|
| `squadId` | string | The id of the squad being used |

Dispatched when entering the game with a squad; both when starting a new game, and when continuing a game in progress.

Example:
```lua
local function handler(squadId)
	LOGF("Entered the game with squadId %s", squadId)
end

modApi.events.onSquadEnteredGame:subscribe(handler)
```

&nbsp;

## `onSquadExitedGame`

| Argument name | Type | Description |
|---------------|------|-------------|
| `squadId` | string | The id of the squad being used |

Dispatched when exiting the game with a squad.

Example:
```lua
local function handler(squadId)
	LOGF("Exited the game with squadId %s", squadId)
end

modApi.events.onSquadExitedGame:subscribe(handler)
```

&nbsp;
