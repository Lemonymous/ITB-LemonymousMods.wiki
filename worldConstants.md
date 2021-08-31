# Table of Contents

* [worldConstants](#worldConstants)
	* [setSpeed](#setSpeed)
	* [resetSpeed](#resetSpeed)
	* [queuedSetSpeed](#queuedSetSpeed)
	* [queuedResetSpeed](#queuedResetSpeed)
	* [getDefaultSpeed](#getDefaultSpeed)
	* [setHeight](#setHeight)
	* [resetHeight](#resetHeight)
	* [queuedSetHeight](#queuedSetHeight)
	* [queuedResetHeight](#queuedResetHeight)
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

Skill effect calls that are affected by world constants:
&nbsp;

| constant | affected methods |
|-|-|
| speed | `effect.AddProjectile`, `effect.AddCharge`, `effect.AddQueuedProjectile`, `effect.AddQueuedCharge` |
| height | `effect.AddArtillery`, `effect.AddLeap`, `effect.AddQueuedArtillery`, `effect.AddQueuedLeap`|
| gravity | `effect.AddArtillery`, `effect.AddLeap`, `effect.AddQueuedArtillery`, `effect.AddQueuedLeap` |
| laserDuration |`effect.AddProjectile`, `effect.AddQueuedProjectile` |

&nbsp;

**NOTE:** Every call to this library must come in pairs, one set and one reset; and any effect methods you call inbetween must use **NO_DELAY** to ensure the set and reset calls are made on the very same update frame.

Example:
```
worldConstants:setSpeed(effect, 10)
effect:AddProjectile(p1, SpaceDamage(p2, 1), "effects/shot_mechtank", NO_DELAY)
worldConstants:resetSpeed(effect)
```

&nbsp;

## `setSpeed`

| Argument name | Type | Description |
|---------------|------|-------------|
| `self` | table | worldConstants itself |
| `effect` | SkillEffect | a skill effect object |
| `speed` | number | the new speed to set |

Changes the speed of any effect:AddProjectile or effect:AddCharge calls in the effect after this function has been called.
&nbsp;
**Note:** Always remember to reset constants back to their default with [resetSpeed](#resetSpeed)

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
&nbsp;
**Note:** Always remember to reset constants back to their default with [queuedResetSpeed](#queuedResetSpeed)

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


## `setHeight`

| Argument name | Type | Description |
|---------------|------|-------------|
| `self` | table | worldConstants itself |
| `effect` | SkillEffect | a skill effect object |
| `height` | number | the new height to set |

Changes the height of any effect:AddArtillery or effect:AddLeap calls in the effect after this function has been called.
&nbsp;
**Note:** Always remember to reset constants back to their default with [resetHeight](#resetHeight)

&nbsp;

## `resetHeight`

| Argument name | Type | Description |
|---------------|------|-------------|
| `self` | table | worldConstants itself |
| `effect` | SkillEffect | a skill effect object |

Resets the height constant to the default value.

&nbsp;

## `queuedSetHeight`

| Argument name | Type | Description |
|---------------|------|-------------|
| `self` | table | worldConstants itself |
| `effect` | SkillEffect | a skill effect object |
| `height` | number | the new height to set |

Queued variant of [setHeight](#setHeight). Changes the height of any effect:AddQueuedArtillery or effect:AddQueuedLeap calls in the effect after this function has been called.
&nbsp;
**Note:** Always remember to reset constants back to their default with [queuedResetHeight](#queuedResetHeight)

&nbsp;

## `queuedResetHeight`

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
&nbsp;
**Note:** Always remember to reset constants back to their default with [resetGravity](#resetGravity)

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
&nbsp;
**Note:** Always remember to reset constants back to their default with [queuedResetGravity](#queuedResetGravity)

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
&nbsp;
**Note:** Always remember to reset constants back to their default with [resetLaserDuration](#resetLaserDuration)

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
&nbsp;
**Note:** Always remember to reset constants back to their default with [queuedResetLaserDuration](#queuedResetLaserDuration)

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
