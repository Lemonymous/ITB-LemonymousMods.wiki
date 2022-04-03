# Table of Contents

* [artilleryArc](#artilleryArc)
* Skil
    * [ArtilleryHeight](#ArtilleryHeight)
    * [GetArtilleryHeight](#GetArtilleryHeight)
    * [UpdateArtilleryHeight](#UpdateArtilleryHeight)

&nbsp;

# `artilleryArc`

A library adding the functionality to preview artillery arc heights in tip images, and on the board when using a skill.

It is mostly automatic. Once the library has executed, it will look for some specific fields in all weapons, which if set, will change the world constants accordingly.

Requires [worldConstants](../worldConstants) and [weaponArmed](../weaponArmed) to be initialized first.

&nbsp;

**NOTE:** Using `artilleryArc` only changes the previewed arc of a weapon. To actually change the artillery arc when firing the weapon, use [worldConstants](../worldConstants).

&nbsp;

# Skill

## `ArtilleryHeight`

(`number`) Setting this field of any skill to a number value will change the world constant height to this value whenever the weapon is armed or displayed in a tip image.

&nbsp;

## `GetArtilleryHeight`

(`function`) Function variant of [ArtilleryHeight](#ArtilleryHeight). If set, it will be called on state changes like armed->unarmed tipimage->armed, etc.
Since it does not update every frame, it cannot be used to dynamically change the height as freely as [UpdateArtilleryHeight](#UpdateArtilleryHeight).

&nbsp;

## `UpdateArtilleryHeight`

(`function`) If set, this function will be called every update frame when this weapon is armed or displayed in a tip image. This can be useful if the artillery height should change dynamically based on some other state than armed/tipimage.

&nbsp;
