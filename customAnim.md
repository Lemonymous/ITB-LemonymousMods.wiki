# Table of Contents

* [CustomAnim](#CustomAnim)
	* [add](#add)
	* [rem](#rem)
	* [get](#get)
	* [events](#events)
		* [onPawnAnimationAdded](#onPawnAnimationAdded)
		* [onTileAnimationAdded](#onTileAnimationAdded)
		* [onPawnAnimationRemoved](#onPawnAnimationRemoved)
		* [onTileAnimationRemoved](#onTileAnimationRemoved)

&nbsp;

# `CustomAnim`

A library providing methods and events to add animations to tiles or units, that will continue to run until removed.

&nbsp;

## `add`

- `nil` &nbsp; `CustomAnim:add(loc, animId, suffix, desc)`
- `nil` &nbsp; `CustomAnim:add(pawnId, animId, suffix, desc)`

| Argument name | Type | Description |
|---------------|------|-------------|
| `loc` | Point | the tile to add the animation to |
| `pawnId` | number | the id of the unit to add the animation to |
| `animId` | string | the animation id we want to add. The animation must exist in `ANIMS` |
| `suffix` (optional) | string | a unique suffix that can be added to make the animation id more unique. Allows for several of the same animation added to the same tile/unit |
| `desc` (optional) | table | a table with title and description to display on the tile |

Adds an animation to a location or unit.

&nbsp;

## `rem`

- `nil` &nbsp; `CustomAnim:rem(loc, animId, suffix)`
- `nil` &nbsp; `CustomAnim:rem(pawnId, animId, suffix)`

Removes the animation with the specified animId + suffix, that has been previously added by CustomAnim to the specified tile or unit.

&nbsp;

## `get`

- `nil` &nbsp; `CustomAnim:get(loc, animId, suffix)`
- `nil` &nbsp; `CustomAnim:get(pawnId, animId, suffix)`

Returns a table detailing the animation with the specified animId + suffix, that has been previously added by CustomAnim to the specified tile or unit.

The returned table has the following format
| Key | Type | Description |
|-----|------|-------------|
| `id` | string | the unique id of this custom animation |
| `animId` | string | the id of the animation that exists in `ANIMS` |
| `time_start` | number | the time (`os.clock()`) that the animation was started |
| `title` | string | the display title for this custom animation; or `nil` if there is none |
| `desc` | string | the display description for this custom animation; or `nil` if there is none |

&nbsp;

# events

CustomAnim tracks all custom animations that are added and removed by all mods. Every subscriber will be called when the individual events are dispatched.

&nbsp;

## `onPawnAnimationAdded`

Dispatched when an animation is added to a unit with CustomAnim.

&nbsp;

Handler function signature:
- `void` &nbsp; `handler(number pawnId, string animId, string suffix)`

Example:
```lua
local handler = function(pawnId, animId, suffix)
	LOGF("Animation %s with full id %s added to pawn with id %s",
		animId,
		animId + suffix,
		pawnId
	)
end

CustomAnim.events.onPawnAnimationAdded:subscribe(handler)
```

&nbsp;

## `onTileAnimationAdded`

Dispatched when an animation is added to a tile with CustomAnim.

&nbsp;

Handler function signature:
- `void` &nbsp; `handler(Point loc, string animId, string suffix)`

Example:
```lua
local handler = function(loc, animId, suffix)
	LOGF("Animation %s with full id %s added to tile %s",
		animId,
		animId + suffix,
		loc
	)
end

CustomAnim.events.onTileAnimationAdded:subscribe(handler)
```

&nbsp;

## `onPawnAnimationRemoved`

Dispatched when an animation is removed from a unit with CustomAnim.

&nbsp;

Handler function signature:
- `void` &nbsp; `handler(number pawnId, string animId, string suffix)`

Example:
```lua
local handler = function(pawnId, animId, suffix)
	LOGF("Animation %s with full id %s removed from pawn with id %s",
		animId,
		animId + suffix,
		pawnId
	)
end

CustomAnim.events.onPawnAnimationRemoved:subscribe(handler)
```

&nbsp;

## `onTileAnimationRemoved`

Dispatched when an animation is removed from a tile with CustomAnim.

&nbsp;

Handler function signature:
- `void` &nbsp; `handler(Point loc, string animId, string suffix)`

Example:
```lua
local handler = function(loc, animId, suffix)
	LOGF("Animation %s with full id %s removed from tile %s",
		animId,
		animId + suffix,
		loc
	)
end

CustomAnim.events.onTileAnimationRemoved:subscribe(handler)
```

&nbsp;
