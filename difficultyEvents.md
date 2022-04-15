# Table of Contents

* [DifficultyEvents](#DifficultyEvents)
* modApi.events
	* [onDifficultyChanged](#onDifficultyChanged)
	* [onRealDifficultyChanged](#onRealDifficultyChanged)

&nbsp;

# `DifficultyEvents`

A module adding difficulty related events to the mod loader's [modApi.events](https://github.com/kartoFlane/ITB-ModLoader/wiki/events).

A global variable of the same name (`DifficultyEvents`) will also be created, keeping track of versioning of this module.

&nbsp;

## `onDifficultyChanged`

| Argument name | Type | Description |
|---------------|------|-------------|
| `difficultyId` | string | The difficulty id changed to |
| `previousDifficultyId` | string | The difficulty id changed from |

Dispatched when difficulty changes. This happens when changing difficulty in the hangar, or when entering a game where the saved difficulty is different than the current difficulty.

Modded difficulties are **included**.

Global difficulty constants:
| Global | Difficulty Id |
|--------|---------------|
| `DIFF_EASY` | 0 |
| `DIFF_NORMAL` | 1 |
| `DIFF_HARD` | 2 |
| `DIFF_VERY_HARD` | 3 |
| `DIFF_IMPOSSIBLE` | 4 |

&nbsp;

Example:
```lua
local function handler(difficultyId, previousDifficultyId)
	local difficulty = GetDifficultyFaceName(difficultyId)
	local previousDifficulty = GetDifficultyFaceName(previousDifficultyId)
	LOGF("Difficulty changed from %s with id %s to %s with id %s",
		difficulty,
		difficultyId,
		previousDifficulty,
		previousDifficultyId
	)
end

modApi.events.onDifficultyChanged:subscribe(handler)
```

&nbsp;

## `onRealDifficultyChanged`

| Argument name | Type | Description |
|---------------|------|-------------|
| `difficultyId` | string | The difficulty id changed to |
| `previousDifficultyId` | string | The difficulty id changed from |

Dispatched when the real difficulty changes. This happens when changing difficulty in the hangar, or when entering a game where the saved difficulty is different than the current difficulty.

Modded difficulties are **excluded**. Modded difficulty id's `DIFF_VERY_HARD` and `DIFF_IMPOSSIBLE` will count as the real difficulty `DIFF_HARD`

Global difficulty constants:
| Global | Difficulty Id |
|--------|---------------|
| `DIFF_EASY` | 0 |
| `DIFF_NORMAL` | 1 |
| `DIFF_HARD` | 2 |

&nbsp;

Example:
```lua
local function handler(difficultyId, previousDifficultyId)
	local difficulty = GetDifficultyFaceName(difficultyId)
	local previousDifficulty = GetDifficultyFaceName(previousDifficultyId)
	LOGF("Real difficulty changed from %s with id %s to %s with id %s",
		difficulty,
		difficultyId,
		previousDifficulty,
		previousDifficultyId
	)
end

modApi.events.onRealDifficultyChanged:subscribe(handler)
```

&nbsp;
