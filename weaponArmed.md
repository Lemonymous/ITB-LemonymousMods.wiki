# Table of Contents

* [armedWeapon](#armedWeapon)
	* [getArmedWeapon](#getArmedWeapon)
	* [isWeaponArmed](#isWeaponArmed)
	* [isAnyWeaponArmed](#isAnyWeaponArmed)
	* events
	    * [onWeaponArmed](#onWeaponArmed)
	    * [onWeaponUnarmed](#onWeaponUnarmed)

&nbsp;

# `armedWeapon`

A library providing functions and events to detect when weapons are being armed and unarmed, and which pawns are responsible.

&nbsp;

## `getArmedWeapon`

| Argument name | Type | Description |
|---------------|------|-------------|
| `self` | table | the armedWeapon library itself |

Returns the base table of current armed weapon, or `nil` if there are none armed.

If a weapon is returned, then the second return value is the `id` of the pawn owning the armed weapon.

&nbsp;

## `isWeaponArmed`

| Argument name | Type | Description |
|---------------|------|-------------|
| `self` | table | the armedWeapon library itself |
| `weapon` | table | the weapon table to check if is currently armed |

Returns `true` if the weapon is currently armed by a pawn; otherwise `false`.

&nbsp;

## `isAnyWeaponArmed`

| Argument name | Type | Description |
|---------------|------|-------------|
| `self` | table | the armedWeapon library itself |

Returns `true` if any weapon is currently armed; otherwise `false`.

&nbsp;

# events

armedWeapon.events is a table containing events that can be used to subscribe function calls to, and have those functions be called when the event is being dispatched.

&nbsp;

## `event.onWeaponArmed`

| Argument name | Type | Description |
|---------------|------|-------------|
| `weapon` | table | the table of the weapon being armed |
| `pawnId` | number | the id of the pawn arming the weapon |

Dispatched when a weapon goes from unarmed to armed.

Example:
```lua
local function onWeaponArmed(weapon, pawnId)
	LOGF("Pawn id %s armed weapon %s", tostring(pawnId), tostring(weapon.__Id))
end

weaponArmed.events.onWeaponArmed:subscribe(onWeaponArmed)
```

&nbsp;

## `event.onWeaponUnarmed`

| Argument name | Type | Description |
|---------------|------|-------------|
| `weapon` | table | the table of the weapon being unarmed |
| `pawnId` | number | the id of the pawn unarming the weapon |

Dispatched when a weapon goes from armed to unarmed.

Example:
```lua
local function onWeaponUnarmed(weapon, pawnId)
	LOGF("Pawn id %s unarmed weapon %s", tostring(pawnId), tostring(weapon.__Id))
end

weaponArmed.events.onWeaponUnarmed:subscribe(onWeaponUnarmed)
```

&nbsp;
