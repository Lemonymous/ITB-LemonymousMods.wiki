# Table of Contents

* [weaponPreview](#weaponPreview)
    * [AddAnimation](#AddAnimation)
    * [AddColor](#AddColor)
    * [AddDamage](#AddDamage)
    * [AddDelay](#AddDelay)
    * [AddDesc](#AddDesc)
    * [AddEmitter](#AddEmitter)
    * [AddFlashing](#AddFlashing)
    * [AddImage](#AddImage)
    * [AddSimpleColor](#AddSimpleColor)
    * [ClearMarks](#ClearMarks)
    * [GetQueuedSkillEffectMarker](#GetQueuedSkillEffectMarker)
    * [GetSkillEffectMarker](#GetSkillEffectMarker)
    * [GetTargetAreaMarker](#GetTargetAreaMarker)
    * [IsQueuedSkillEffectMarker](#IsQueuedSkillEffectMarker)
    * [IsSkillEffectMarker](#IsSkillEffectMarker)
    * [IsTargetAreaMarker](#IsTargetAreaMarker)
    * [ResetQueuedSkillEffectTimer](#ResetQueuedSkillEffectTimer)
    * [ResetSkillEffectTimer](#ResetSkillEffectTimer)
    * [ResetTargetAreaTimer](#ResetTargetAreaTimer)
    * [SetLooping](#SetLooping)
    * [events](#events)
		* [onQueuedSkillEffectHidden](#onQueuedSkillEffectHidden)
		* [onQueuedSkillEffectShown](#onQueuedSkillEffectShown)
		* [onSkillEffectHidden](#onSkillEffectHidden)
		* [onSkillEffectShown](#onSkillEffectShown)
		* [onTargetAreaHidden](#onTargetAreaHidden)
		* [onTargetAreaShown](#onTargetAreaShown)

&nbsp;

# `weaponPreview`

A library with methods that can be used in non-queued skills' GetTargetArea and GetSkillEffect methods; and in queued skills' GetSkillEffect method.

The methods adds preview marks on the in-game board when activating the skills. Since they only adds to the preview, the effects they display will not alter the board state when the skill is used. This can be useful to for example add back lost information due to having coded parts of the skill within scripts, which won't display by default.

It can also be used to add animations, emitters or other cool effects to the attack preview.

When using several methods (like two animations) for the same skill, it is possible to run them on top of each other, or to run them in sequence, depending on how you set it up.

The library also comes with a set of functions and events that can be used to get information about the current state of which unit is marking the board and with what weapon.

## Terminology:

### `preview`
The collection of all `mark`s added during a GetTargetArea or GetSkillEffect

### `mark`
Calling any of the methods starting with `Add-` adds a `mark` to the `preview`

### `length`
`mark`s can have a `length`. Most marks has a `length` of zero (`0`). The total `length` of the `preview` will be the smallest `length` needed to contain all `mark`'s `lengths`. If all `mark`s starts at the same time, the total `length` will be the largest `length` of any `mark`.

Methods that can add length:
| method |
| - |
| [AddDelay](#AddDelay) |
| [AddAnimation](#AddAnimation) |

### `duration`
`mark`s can have a `duration`. If not specified, it is `infinite`. The `duration` is what specifies how long the `mark` will be displayed from when it starts playing. `duration` does not change `length`.

### `delay`
`delay` can be added to the `preview` to space out when the next `mark` added will begin playing. This will also space out `mark`s so the total `length` of the `preview` will increase.

Methods that can add delay:
| method |
| - |
| [AddDelay](#AddDelay) |
| [AddAnimation](#AddAnimation) |

### `loop`
By default the `preview` will be looping. This can be disabled with [SetLooping](#SetLooping)(false). Animations with the animation field `Loop` set to `true` will loop for the entire `preview` regardless however.

&nbsp;

## `AddAnimation`

- `void` &nbsp; `weaponPreview:AddAnimation(point, animation, delay)`

| Argument name | Type | Description |
|---------------|------|-------------|
| `point` | Point | The location on the board to add the animation |
| `animation` | string | The name of the animation in the `ANIMS` table |
| `delay` | number | (Optional) Pass `ANIM_DELAY` to add a delay equal to the duration of this animation |

&nbsp;

Adds a [mark](#mark) to the [preview](#preview), playing an `animation` on a `point` on the board. Most animations should work out of the box.

If the animation's field `Loop` is equal to `true`, the animation will play for the entire [preview](#preview).

The [duration](#duration) and [length](#length) of this [mark](#mark) is defined by the total length of the animation in the `ANIMS` table.

If `ANIM_DELAY` is passed as Argument #3, then a [delay](#delay) will be added before the next [mark](#mark)

Example:
```lua
local point = Point(0, 0) 
local anim = "FireBack" 
weaponPreview:AddAnimation(point, anim)
```

&nbsp;

## `AddColor`

- `void` &nbsp; `weaponPreview:AddColor(point, gl_color, duration)`

| Argument name | Type | Description |
|---------------|------|-------------|
| `point` | Point | The location on the board to display the color |
| `gl_color` | GL_Color | The color to display |
| `duration` | number | (Optional) The duration to display the color. Defaults to `infinite` |

&nbsp;

Adds a [mark](#mark) to the [preview](#preview), displaying a color on a `point` on the board.

Example:
```lua
local point = Point(0, 0) 
local color = GL_Color(255, 255, 255, 255) 
weaponPreview:AddColor(point, anim)
```

&nbsp;

## `AddDamage`

- `void` &nbsp; `weaponPreview:AddDamage(spaceDamage, duration)`

| Argument name | Type | Description |
|---------------|------|-------------|
| `spaceDamage` | SpaceDamage | The SpaceDamage object to display |
| `duration` | number | (Optional) The duration to display the SpaceDamage object. Defaults to `infinite` |

&nbsp;

Adds a [mark](#mark) to the [preview](#preview), displaying a SpaceDamage object on the board.

Example:
```lua
local point = Point(0, 0) 
local damage = 2 
local spaceDamage = SpaceDamage(point, damage) 
weaponPreview:AddDamage(spaceDamage)
```

&nbsp;

## `AddDelay`

- `void` &nbsp; `weaponPreview:AddDelay(delay)`

| Argument name | Type | Description |
|---------------|------|-------------|
| `delay` | number | The delay to wait before displaying the next mark |

&nbsp;

Adds a [mark](#mark) to the [preview](#preview), adding a delay before the next [mark](#mark), and has a [length](#length) of the same amount.

Example:
```lua
local delayInSeconds = 1 
weaponPreview:AddDelay(delayInSeconds)
```

&nbsp;

## `AddDesc`

- `void` &nbsp; `weaponPreview:AddDesc(point, desc, isDeadly, duration)`

| Argument name | Type | Description |
|---------------|------|-------------|
| `point` | Point | The location on the board to display the tile description |
| `desc` | string | The description to display for the tile |
| `isDeadly` | boolean | (Optional) Whether to mark the tile as deadly or not. Defaults to `true` |
| `duration` | number | (Optional) The duration to display the description object. Defaults to `infinite` |

&nbsp;

Adds a [mark](#mark) to the [preview](#preview), displaying a description for the specified tile.

Example:
```lua
local point = Point(0, 0) 
local description = "This is a dangerous tile" 
weaponPreview:AddDesc(point, description)
```

&nbsp;

## `AddEmitter`

- `void` &nbsp; `weaponPreview:AddEmitter(point, emitter, duration)`

| Argument name | Type | Description |
|---------------|------|-------------|
| `point` | Point | The location on the board to display the emitter |
| `emitter` | string | The internal name for the emitter |
| `duration` | number | (Optional) The duration to display the emitter. Defaults to `infinite` |

&nbsp;

Adds a [mark](#mark) to the [preview](#preview), playing an emitter on a `point` on the board.

Example:
```lua
local point = Point(0, 0) 
local emitter = "Emitter_tiles_grass" 
weaponPreview:AddEmitter(point, emitter)
```

&nbsp;

## `AddFlashing`

- `void` &nbsp; `weaponPreview:AddFlashing(point, flash, duration)`

| Argument name | Type | Description |
|---------------|------|-------------|
| `point` | Point | The location on the board to cause to flash |
| `flash` | boolean | (Optional) Whether to cause the grid icons on a tile to start flashing or not. Defaults to `true` |
| `duration` | number | (Optional) The duration to play the flashing. Defaults to `infinite` |

&nbsp;

Adds a [mark](#mark) to the [preview](#preview), causing grid icons of buildings to flash on a `point` on the board.

Example:
```lua
local point = Point(0, 0) 
weaponPreview:AddFlashing(point)
```

&nbsp;

## `AddImage`

- `void` &nbsp; `weaponPreview:AddImage(point, path, gl_color, duration)`

| Argument name | Type | Description |
|---------------|------|-------------|
| `point` | Point | The location on the board to display the image |
| `path` | string | The path to the image to display |
| `gl_color` | GL_Color | The color tint added to the image |
| `duration` | number | (Optional) The duration to display the image. Defaults to `infinite` |

&nbsp;

Adds a [mark](#mark) to the [preview](#preview), displaying an image on a `point` on the board.

Example:
```lua
local point = Point(0, 0) 
local path = "img/combat/tile_icon/tile_rock.png" 
local gl_color = GL_Color(255, 255, 255, 255) 
weaponPreview:AddImage(point, path, gl_color)
```

&nbsp;

## `AddSimpleColor`

- `void` &nbsp; `weaponPreview:AddSimpleColor(point, gl_color, duration)`

| Argument name | Type | Description |
|---------------|------|-------------|
| `point` | Point | The location on the board to display the color |
| `gl_color` | GL_Color | The color to display |
| `duration` | number | (Optional) The duration to display the color. Defaults to `infinite` |

&nbsp;

Adds a [mark](#mark) to the [preview](#preview), displaying a color on a `point` on the board. Simple colors can not stack.

Example:
```lua
local point = Point(0, 0) 
local gl_color = GL_Color(255, 255, 255, 255) 
weaponPreview:AddSimpleColor(point, gl_color)
```

&nbsp;

## `ClearMarks`

- `void` &nbsp; `weaponPreview:ClearMarks()`

&nbsp;

Clears all [mark](#mark)s added to the [preview](#preview). Added for brevity.

Example:
```lua
weaponPreview:ClearMarks()
```

&nbsp;

## `GetQueuedSkillEffectMarker`

- `number`, `string`, `number` &nbsp; `weaponPreview:GetQueuedSkillEffectMarker()`

&nbsp;

Returns 3 variables describing the queued weapon currently marking the board. A queued weapon will mark the board when a unit that is queueing a weapon is highlighted, and there is no armed weapon marking the board with `GetSkillEffect`. If there's currently no queued weapon marking the board, this function will return `-1, "", -1`.

| Variable name | Type | Description |
|---------------|------|-------------|
| pawnId | number | The id of the pawn marking the board |
| weapon | string | The queued weapon marking the board |
| weaponIndex | number | The weapon index of the weapon marking the board |

| Weapon Index | Description |
|--------------|-------------|
| -1 | No Weapon |
| 0 | Move |
| 1 | Primary Weapon |
| 2 | Secondary Weapon |
| 50 | Repair Skill |

Example:
```lua
LOGF("Pawn with id %q, with weapon %s in weapon index %s is currently marking the board", weaponPreview:GetQueuedSkillEffectMarker())
```

&nbsp;

## `GetSkillEffectMarker`

- `number`, `string`, `number` &nbsp; `weaponPreview:GetSkillEffectMarker()`

&nbsp;

Returns 3 variables describing the armed weapon currently marking the board with its `GetSkillEffect`. An armed weapon will mark the board with its `GetSkillEffect` when it's armed and highlighting a valid tile as defined by its `GetTargetArea`. If there's no armed weapon currently marking the board with its `GetSkillEffect`, this function will return `-1, "", -1`.

| Variable name | Type | Description |
|---------------|------|-------------|
| pawnId | number | The id of the pawn marking the board |
| weapon | string | The armed weapon marking the board |
| weaponIndex | number | The weapon index of the weapon marking the board |

| Weapon Index | Description |
|--------------|-------------|
| -1 | No Weapon |
| 0 | Move |
| 1 | Primary Weapon |
| 2 | Secondary Weapon |
| 50 | Repair Skill |

Example:
```lua
LOGF("Pawn with id %q, with weapon %s in weapon index %s is currently marking the board", weaponPreview:GetSkillEffectMarker())
```

&nbsp;

## `GetTargetAreaMarker`

- `number`, `string`, `number` &nbsp; `weaponPreview:GetTargetAreaMarker()`

&nbsp;

Returns 3 variables describing the armed weapon currently marking the board with its `GetTargetArea`. An armed weapon will continuously mark the board with its `GetTargetArea` whenever it's armed. If there's no armed weapon currently marking the board, this function will return `-1, "", -1`.

| Variable name | Type | Description |
|---------------|------|-------------|
| pawnId | number | The id of the pawn marking the board |
| weapon | string | The armed weapon marking the board |
| weaponIndex | number | The weapon index of the weapon marking the board |

| Weapon Index | Description |
|--------------|-------------|
| -1 | No Weapon |
| 0 | Move |
| 1 | Primary Weapon |
| 2 | Secondary Weapon |
| 50 | Repair Skill |

Example:
```lua
LOGF("Pawn with id %q, with weapon %s in weapon index %s is currently marking the board", weaponPreview:GetTargetAreaMarker())
```

&nbsp;

## `IsQueuedSkillEffectMarker`

- `boolean` &nbsp; `weaponPreview:IsQueuedSkillEffectMarker()`

&nbsp;

Returns `true` if there is currently a queued weapon marking the board; otherwise `false`. A queued weapon will mark the board when a unit that is queueing a weapon is highlighted, and there is no armed weapon marking the board with `GetSkillEffect`.

Example:
```lua
LOGF("A queued weapon is currently marking the board: %s", weaponPreview:IsQueuedSkillEffectMarker())
```

&nbsp;

## `IsSkillEffectMarker`

- `boolean` &nbsp; `weaponPreview:IsSkillEffectMarker()`

&nbsp;

Returns `true` if there's currently an armed weapon marking the board with its `GetSkillEffect`; otherwise `false`. An armed weapon will mark the board with its `GetSkillEffect` when it's armed and highlighting a valid tile as defined by its `GetTargetArea`.

Example:
```lua
LOGF("An armed weapon is currently marking the board with 'GetSkillEffect': %s", weaponPreview:IsSkillEffectMarker())
```

&nbsp;

## `IsTargetAreaMarker`

- `boolean` &nbsp; `weaponPreview:IsTargetAreaMarker()`

&nbsp;

Returns `true` if there's currently an armed weapon marking the board with its `GetTargetArea`; otherwise `false`. An armed weapon will continuously mark the board with its `GetTargetArea` whenever it's armed.

Example:
```lua
LOGF("An armed weapon is currently marking the board with 'GetTargetArea': %s", weaponPreview:IsTargetAreaMarker())
```

&nbsp;

## `ResetQueuedSkillEffectTimer`

- `void` &nbsp; `weaponPreview:ResetQueuedSkillEffectTimer()`

&nbsp;

Resets the timer used to keep track of which [mark](#mark) to play during a [preview](#preview) of a queued weapon's `GetSkillEffect`.

Example:
```lua
weaponPreview:ResetQueuedSkillEffectTimer()
```

&nbsp;

## `ResetSkillEffectTimer`

- `void` &nbsp; `weaponPreview:ResetSkillEffectTimer()`

&nbsp;

Resets the timer used to keep track of which [mark](#mark) to play during a [preview](#preview) of an armed weapon's `GetSkillEffect`. Can for instance be used in the beginning of `GetSkillEffect` to force a [preview](#preview) to always start from the beginning when targetting a new tile.

Example:
```lua
weaponPreview:ResetSkillEffectTimer()
```

&nbsp;

## `ResetTargetAreaTimer`

- `void` &nbsp; `weaponPreview:ResetTargetAreaTimer()`

&nbsp;

Resets the timer used to keep track of which [mark](#mark) to play during a [preview](#preview) of an armed weapon's `GetTargetArea`.

Example:
```lua
weaponPreview:ResetTargetAreaTimer()
```

&nbsp;

## `SetLooping`

- `void` &nbsp; `weaponPreview:SetLooping(loop)`

| Argument name | Type | Description |
|---------------|------|-------------|
| `loop` | boolean | Whether to enable or disable looping. Defaults to `true` |

&nbsp;

Disables looping if `false`. Otherwise enables looping.

Example:
```lua
weaponPreview:SetLooping(false)
```

&nbsp;

# events

The following events can be subscribed to, in order to be informed when the current marker changes.

Documentation on how to use events: [Event System](https://github.com/kartoFlane/ITB-ModLoader/wiki/Event-system)

&nbsp;

## `onQueuedSkillEffectHidden`

- `void` &nbsp; `onQueuedSkillEffectHidden:subscribe(eventHandler)`

| Argument name | Type | Description |
|---------------|------|-------------|
| `pawnId` | number | The id of the pawn queueing the weapon |
| `weapon` | string | The weapon being queued |
| `weaponIndex` | number | The weapon index of the weapon being queued |

&nbsp;

Dispatched when a queued weapon stops marking the board. A queued weapon will mark the board when a unit that is queueing a weapon is highlighted, and there is no armed weapon marking the board with `GetSkillEffect`.

Example:
```lua
local handler = function(pawnId, weapon, weaponIndex)
	LOGF(
		"Pawn with pawnId %s stopped marking with "..
		"its queued weapon %q with weapon index %s",
		pawnId,
		weapon,
		weaponIndex
	)
end

weaponPreview.events.onQueuedSkillEffectHidden:subscribe(handler)
```

&nbsp;

## `onQueuedSkillEffectShown`

- `void` &nbsp; `onQueuedSkillEffectShown:subscribe(eventHandler)`

| Argument name | Type | Description |
|---------------|------|-------------|
| `pawnId` | number | The id of the pawn queueing the weapon |
| `weapon` | string | The weapon being queued |
| `weaponIndex` | number | The weapon index of the weapon being queued |

&nbsp;

Dispatched when a queued weapon begins marking the board. A queued weapon will mark the board when a unit that is queueing a weapon is highlighted, and there is no armed weapon marking the board with `GetSkillEffect`.

Example:
```lua
local handler = function(pawnId, weapon, weaponIndex)
	LOGF(
		"Pawn with pawnId %s started marking with "..
		"its queued weapon %q with weapon index %s",
		pawnId,
		weapon,
		weaponIndex
	)
end

weaponPreview.events.onQueuedSkillEffectShown:subscribe(handler)
```

&nbsp;

## `onSkillEffectHidden`

- `void` &nbsp; `onSkillEffectHidden:subscribe(eventHandler)`

| Argument name | Type | Description |
|---------------|------|-------------|
| `pawnId` | number | The id of the pawn arming the weapon |
| `weapon` | string | The weapon being armed |
| `weaponIndex` | number | The weapon index of the weapon being armed |

&nbsp;

Dispatched when an armed weapon stops marking the board with its `GetSkillEffect`. An armed weapon will mark the board with its `GetSkillEffect` when it's armed and highlighting a valid tile as defined by its `GetTargetArea`.

Example:
```lua
local handler = function(pawnId, weapon, weaponIndex)
	LOGF(
		"Pawn with pawnId %s stopped marking with "..
		"GetSkillEffect with its armed weapon %q "..
		"with weapon index %s",
		pawnId,
		weapon,
		weaponIndex
	)
end

weaponPreview.events.onSkillEffectHidden:subscribe(handler)
```

&nbsp;

## `onSkillEffectShown`

- `void` &nbsp; `onSkillEffectShown:subscribe(eventHandler)`

| Argument name | Type | Description |
|---------------|------|-------------|
| `pawnId` | number | The id of the pawn arming the weapon |
| `weapon` | string | The weapon being armed |
| `weaponIndex` | number | The weapon index of the weapon being armed |

&nbsp;

Dispatched when an armed weapon begins marking the board with its `GetSkillEffect`. An armed weapon will mark the board with its `GetSkillEffect` when it's armed and highlighting a valid tile as defined by its `GetTargetArea`.

Example:
```lua
local handler = function(pawnId, weapon, weaponIndex)
	LOGF(
		"Pawn with pawnId %s started marking with "..
		"GetSkillEffect with its armed weapon %q "..
		"with weapon index %s",
		pawnId,
		weapon,
		weaponIndex
	)
end

weaponPreview.events.onSkillEffectShown:subscribe(handler)
```

&nbsp;

## `onTargetAreaHidden`

- `void` &nbsp; `onTargetAreaHidden:subscribe(eventHandler)`

| Argument name | Type | Description |
|---------------|------|-------------|
| `pawnId` | number | The id of the pawn arming the weapon |
| `weapon` | string | The weapon being armed |
| `weaponIndex` | number | The weapon index of the weapon being armed |

&nbsp;

Dispatched when an armed weapon stops marking the board with its `GetTargetArea`. An armed weapon will continuously mark the board with its `GetTargetArea` whenever it's armed.

Example:
```lua
local handler = function(pawnId, weapon, weaponIndex)
	LOGF(
		"Pawn with pawnId %s stopped marking with "..
		"GetTargetArea with its armed weapon %q "..
		"with weapon index %s",
		pawnId,
		weapon,
		weaponIndex
	)
end

weaponPreview.events.onTargetAreaHidden:subscribe(handler)
```

&nbsp;

## `onTargetAreaShown`

- `void` &nbsp; `onTargetAreaShown:subscribe(eventHandler)`

| Argument name | Type | Description |
|---------------|------|-------------|
| `pawnId` | number | The id of the pawn arming the weapon |
| `weapon` | string | The weapon being armed |
| `weaponIndex` | number | The weapon index of the weapon being armed |

&nbsp;

Dispatched when an armed weapon starts marking the board with its `GetTargetArea`. An armed weapon will continuously mark the board with its `GetTargetArea` whenever it's armed.

Example:
```lua
local handler = function(pawnId, weapon, weaponIndex)
	LOGF(
		"Pawn with pawnId %s started marking with "..
		"GetTargetArea with its armed weapon %q "..
		"with weapon index %s",
		pawnId,
		weapon,
		weaponIndex
	)
end

weaponPreview.events.onTargetAreaShown:subscribe(handler)
```

&nbsp;