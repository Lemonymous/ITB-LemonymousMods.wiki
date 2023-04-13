# Table of Contents

* [worldConstants](#worldConstants)
	* [setSpeed](#setSpeed)
	* [resetSpeed](#resetSpeed)
	* [queuedSetSpeed](#queuedSetSpeed)
	* [queuedResetSpeed](#queuedResetSpeed)
	* [getDefaultSpeed](#getDefaultSpeed)
	* [setHeight](#setHeight-DEPRECATED) **(DEPRECATED)**
	* [resetHeight](#resetHeight-DEPRECATED) **(DEPRECATED)**
	* [queuedSetHeight](#queuedSetHeight-DEPRECATED) **(DEPRECATED)**
	* [queuedResetHeight](#queuedResetHeight-DEPRECATED) **(DEPRECATED)**
	* [getDefaultHeight](#getDefaultHeight)
	* [setGravity](#setGravity)
	* [resetGravity](#resetGravity)
	* [queuedSetGravity](#queuedSetGravity)
	* [queuedResetGravity](#queuedResetGravity)
	* [getDefaultGravity](#getDefaultGravity)
	* [setLaserDuration](#setLaserDuration)
	* [resetLaserDuration](#resetLaserDuration)
	* [queuedSetLaserDuration](#queuedSetLaserDuration)
	* [queuedResetLaserDuration](#queuedResetLaserDuration)
	* [getDefaultLaserDuration](#getDefaultLaserDuration)

&nbsp;

# `worldConstants`

A library providing functions to change world constants during a skill effect.

**NOTE**: [setHeight](#setHeight), [resetHeight](#resetHeight), [queuedSetHeight](#queuedSetHeight) and [queuedResetHeight](#queuedResetHeight) are **deprecated**. The library [artilleryArc](../artilleryArc) does the job of these functions better.

&nbsp;

Skill effect calls that are affected by world constants:
&nbsp;

| constant | affected methods |
|-|-|
| speed | `effect.AddProjectile`, `effect.AddCharge`, `effect.AddQueuedProjectile`, `effect.AddQueuedCharge` |
| height **(DEPRECATED)** | `effect.AddArtillery`, `effect.AddLeap`, `effect.AddQueuedArtillery`, `effect.AddQueuedLeap`|
| gravity | `effect.AddArtillery`, `effect.AddLeap`, `effect.AddQueuedArtillery`, `effect.AddQueuedLeap` |
| laserDuration |`effect.AddProjectile`, `effect.AddQueuedProjectile` |

&nbsp;

**NOTE:** Every call to this library must come in pairs, one set and one reset; and any effect methods you call inbetween **must** use **NO_DELAY** to ensure the set and reset calls are made on the very same update frame.

Example:
```lua
worldConstants:setSpeed(effect, 10)
effect:AddProjectile(p1, SpaceDamage(p2, 1), "effects/shot_mechtank", NO_DELAY)
worldConstants:resetSpeed(effect)
```

If you want something to happen at the tail end of the projectile/charge/artillery/leap, you can use `AddDelay` or `AddQueuedDelay`. The delay you want to set varies depending on whether it is a projectile/charge or an artillery/leap. If gravity is changed, then I don't know what the correct delay would be.

For projeciles and charge ([setSpeed](#setSpeed)) the delay is: **_**0.08 * distance_traveled * [getDefaultSpeed()](#getDefaultSpeed) / new_speed**_**. This results in 0.08 seconds delay per tile traveled with default speed, and a shorter delay the greater the speed is.

Lasers are instant so what delay you want to use is up to you.

Example for adding tile bounce on projectile impact:
```lua
local new_speed = 3
local damage_event = SpaceDamage(p2, 1)
local distance_traveled = p1:Manhattan(p2)

worldConstants:setSpeed(effect, new_speed)
effect:AddArtillery(p1, damage_event, "effects/shot_mechtank", NO_DELAY)
worldConstants:reseSpeed(effect)

effect:AddDelay(0.08 * distance_traveled * worldConstants:getDefaultHeight() / new_speed)

effect:AddBounce(2)
```

**DEPRECATED:**
_For artillery and leap ([setHeight](#setHeight)) the delay is : **0.8 * new_height / [getDefaultHeight()](#getDefaultHeight)**. This results in 0.8 seconds delay for an arc with default height, and a longer delay the greater the height is._

&nbsp;

## `setSpeed`

| Argument name | Type | Description |
|---------------|------|-------------|
| `self` | table | worldConstants itself |
| `effect` | SkillEffect | a skill effect object |
| `speed` | number | the new speed to set |

Changes the speed of any effect:AddProjectile or effect:AddCharge calls in the effect after this function has been called.

**Note 1:** Always remember to reset constants back to their default with [resetSpeed](#resetSpeed)

**Note 2:** Always remember to use **NO_DELAY**, and manually add delays with `AddDelay` after using [resetSpeed](#resetSpeed) (see [worldConstants](#worldConstants))

&nbsp;

## `resetSpeed`

| Argument name | Type | Description |
|---------------|------|-------------|
| `self` | table | worldConstants itself |
| `effect` | SkillEffect | a skill effect object |

Resets the speed constant to the default value.

&nbsp;

## `queuedSetSpeed`

| Argument name | Type | Description |
|---------------|------|-------------|
| `self` | table | worldConstants itself |
| `effect` | SkillEffect | a skill effect object |
| `speed` | number | the new speed to set |

Queued variant of [setSpeed](#setSpeed). Changes the speed of any effect:AddQueuedProjectile or effect:AddQueuedCharge calls in the effect after this function has been called.

**Note 1:** Always remember to reset constants back to their default with [queuedResetSpeed](#queuedResetSpeed)

**Note 2:** Always remember to use **NO_DELAY**, and manually add delays with `AddQueuedDelay` after using [queuedResetSpeed](#queuedResetSpeed) (see [worldConstants](#worldConstants))

&nbsp;

## `queuedResetSpeed`

| Argument name | Type | Description |
|---------------|------|-------------|
| `self` | table | worldConstants itself |
| `effect` | SkillEffect | a skill effect object |

Queued variant of [resetSpeed](#resetSpeed). Resets the speed constant to the default value.

&nbsp;

## `getDefaultSpeed`

| Argument name | Type | Description |
|---------------|------|-------------|
| `self` | table | worldConstants itself |

Returns the default world constant value for speed.

&nbsp;


## `setHeight` (**DEPRECATED**)

| Argument name | Type | Description |
|---------------|------|-------------|
| `self` | table | worldConstants itself |
| `effect` | SkillEffect | a skill effect object |
| `height` | number | the new height to set |

Changes the height of any effect:AddArtillery or effect:AddLeap calls in the effect after this function has been called.

**Note 1:** Always remember to reset constants back to their default with [resetHeight](#resetHeight)

**Note 2:** Always remember to use **NO_DELAY**, and manually add delays with `AddDelay` after using [resetHeight](#resetHeight) (see [worldConstants](#worldConstants))

&nbsp;

## `resetHeight` (**DEPRECATED**)

| Argument name | Type | Description |
|---------------|------|-------------|
| `self` | table | worldConstants itself |
| `effect` | SkillEffect | a skill effect object |

Resets the height constant to the default value.

&nbsp;

## `queuedSetHeight` (**DEPRECATED**)

| Argument name | Type | Description |
|---------------|------|-------------|
| `self` | table | worldConstants itself |
| `effect` | SkillEffect | a skill effect object |
| `height` | number | the new height to set |

Queued variant of [setHeight](#setHeight). Changes the height of any effect:AddQueuedArtillery or effect:AddQueuedLeap calls in the effect after this function has been called.

**Note 1:** Always remember to reset constants back to their default with [queuedResetHeight](#queuedResetHeight)

**Note 2:** Always remember to use **NO_DELAY**, and manually add delays with `AddQueuedDelay` after using [queuedResetHeight](#queuedResetHeight) (see [worldConstants](#worldConstants))

&nbsp;

## `queuedResetHeight` (**DEPRECATED**)

| Argument name | Type | Description |
|---------------|------|-------------|
| `self` | table | worldConstants itself |
| `effect` | SkillEffect | a skill effect object |

Queued variant of [resetHeight](#resetHeight). Resets the height constant to the default value.

&nbsp;

## `getDefaultHeight`

| Argument name | Type | Description |
|---------------|------|-------------|
| `self` | table | worldConstants itself |

Returns the default world constant value for height.

&nbsp;


## `setGravity`

| Argument name | Type | Description |
|---------------|------|-------------|
| `self` | table | worldConstants itself |
| `effect` | SkillEffect | a skill effect object |
| `gravity` | number | the new gravity to set |

Changes the gravity of any effect:AddArtillery or effect:AddLeap calls in the effect after this function has been called.

**Note 1:** Always remember to reset constants back to their default with [resetGravity](#resetGravity)

**Note 2:** Always remember to use **NO_DELAY**, and manually add delays with `AddDelay` after using [resetGravity](#resetGravity) (see [worldConstants](#worldConstants))

&nbsp;

## `resetGravity`

| Argument name | Type | Description |
|---------------|------|-------------|
| `self` | table | worldConstants itself |
| `effect` | SkillEffect | a skill effect object |

Resets the gravity constant to the default value.

&nbsp;

## `queuedSetGravity`

| Argument name | Type | Description |
|---------------|------|-------------|
| `self` | table | worldConstants itself |
| `effect` | SkillEffect | a skill effect object |
| `gravity` | number | the new gravity to set |

Queued variant of [setGravity](#setGravity). Changes the gravity of any effect:AddQueuedArtillery or effect:AddQueuedLeap calls in the effect after this function has been called.

**Note 1:** Always remember to reset constants back to their default with [queuedResetGravity](#queuedResetGravity)

**Note 2:** Always remember to use **NO_DELAY**, and manually add delays with `AddQueuedDelay` after using [queuedResetGravity](#queuedResetGravity) (see [worldConstants](#worldConstants))

&nbsp;

## `queuedResetGravity`

| Argument name | Type | Description |
|---------------|------|-------------|
| `self` | table | worldConstants itself |
| `effect` | SkillEffect | a skill effect object |

Queued variant of [resetGravity](#resetGravity). Resets the gravity constant to the default value.

&nbsp;

## `getDefaultGravity`

| Argument name | Type | Description |
|---------------|------|-------------|
| `self` | table | worldConstants itself |

Returns the default world constant value for gravity.

&nbsp;


## `setLaserDuration`

| Argument name | Type | Description |
|---------------|------|-------------|
| `self` | table | worldConstants itself |
| `effect` | SkillEffect | a skill effect object |
| `duration` | number | the new laser duration to set |

Changes the laser duration of any effect:AddProjectile calls in the effect after this function has been called.

**Note 1:** Always remember to reset constants back to their default with [resetLaserDuration](#resetLaserDuration)

**Note 2:** Always remember to use **NO_DELAY**, and manually add delays with `AddDelay` after using [resetLaserDuration](#resetLaserDuration) (see [worldConstants](#worldConstants))

&nbsp;

## `resetLaserDuration`

| Argument name | Type | Description |
|---------------|------|-------------|
| `self` | table | worldConstants itself |
| `effect` | SkillEffect | a skill effect object |

Resets the laser duration constant to the default value.

&nbsp;

## `queuedSetLaserDuration`

| Argument name | Type | Description |
|---------------|------|-------------|
| `self` | table | worldConstants itself |
| `effect` | SkillEffect | a skill effect object |
| `duration` | number | the new laser duration to set |

Queued variant of [setLaserDuration](#setLaserDuration). Changes the laser duration of any effect:AddProjectile calls in the effect after this function has been called.

**Note 1:** Always remember to reset constants back to their default with [queuedResetLaserDuration](#queuedResetLaserDuration)

**Note 2:** Always remember to use **NO_DELAY**, and manually add delays with `AddQueuedDelay` after using [queuedResetLaserDuration](#queuedResetLaserDuration) (see [worldConstants](#worldConstants))

&nbsp;

## `queuedResetLaserDuration`

| Argument name | Type | Description |
|---------------|------|-------------|
| `self` | table | worldConstants itself |
| `effect` | SkillEffect | a skill effect object |

Queued variant of [resetLaserDuration](#resetLaserDuration). Resets the laser duration constant to the default value.

&nbsp;

## `getDefaultLaserDuration`

| Argument name | Type | Description |
|---------------|------|-------------|
| `self` | table | worldConstants itself |

Returns the default world constant value for laser duration.

&nbsp;
