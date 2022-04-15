# Table of Contents

* [AttackEvents](#AttackEvents)
	* [getCurrentAttackInfo](#getCurrentAttackInfo)
* modApi.events
	* [onAttackStart](#onAttackStart)
	* [onAttackResolved](#onAttackResolved)

&nbsp;

# `AttackEvents`

A module adding attack related events to the mod loader's [modApi.events](https://github.com/kartoFlane/ITB-ModLoader/wiki/events).

A global variable of the same name (`AttackEvents`) will also be created, keeping track of versioning of this module.

Requires [modApiExt](https://github.com/kartoFlane/ITB-ModUtils) and `EventifyModApiExtHooks` being initialized first.

&nbsp;

## `getCurrentAttackInfo`

Returns a table of information about the current attack in progress, if one exists, or `nil` if not.

Return table:
| Table Field | Type | Description |
|-------------|------|-------------|
| `mission` | table | A table holding information about the current mission |
| `pawn` | userdata | The pawn using the skill |
| `weaponId` | string | Id of the skill being used |
| `p1` | Point | `p1` argument to `GetSkillEffect`; position of the pawn using the skill |
| `p2` | Point | `p2` argument to `GetSkillEffect`; the targeted point on which to use the skill 

&nbsp;

## `onAttackStart`

| Argument name | Type | Description |
|---------------|------|-------------|
| `mission` | table | A table holding information about the current mission |
| `pawn` | userdata | The pawn using the skill |
| `weaponId` | string | Id of the skill being used |
| `p1` | Point | `p1` argument to `GetSkillEffect`; position of the pawn using the skill |
| `p2` | Point | `p2` argument to `GetSkillEffect`; the targeted point on which to use the skill |

Dispatched when a unit begins executing an attack (including `Move`). It will not be dispatched from attacks carried out in a tip image.

Example:
```lua
local function handler(mission, pawn, weaponId, p1, p2)
	LOGF("%s used by %s at %s has started", weaponId, pawn:GetMechName(), p2:GetString())
end

modApi.events.onAttackStart:subscribe(handler)
```

&nbsp;

## `onAttackResolved`

| Argument name | Type | Description |
|---------------|------|-------------|
| `mission` | table | A table holding information about the current mission |
| `pawn` | userdata | The pawn using the skill |
| `weaponId` | string | Id of the skill being used |
| `p1` | Point | `p1` argument to `GetSkillEffect`; position of the pawn using the skill |
| `p2` | Point | `p2` argument to `GetSkillEffect`; the targeted point on which to use the skill |

Dispatched when a unit's attack (including `Move`) has completely resolved, and the board is no longer busy. The full outcome of the weapon shall now have been resolved.

Example:
```lua
local function handler(mission, pawn, weaponId, p1, p2)
	LOGF("%s used by %s at %s has been completely resolved", weaponId, pawn:GetMechName(), p2:GetString())
end

modApi.events.onAttackResolved:subscribe(handler)
```

&nbsp;
