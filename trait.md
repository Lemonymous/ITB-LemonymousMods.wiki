# Table of Contents

* [trait](#trait)
	* [add](#add)
	* [update](#update)

&nbsp;

# `trait`

A library providing functionality for adding traits to pawns.
Traits are purely visual - displaying an icon and a description.
Only one trait can be visible on a unit at the same time.

&nbsp;

## `add`

| Argument name | Type | Description |
|---------------|------|-------------|
| `trait` | table | A table with fields describing the trait being added |

The `trait` object, passed as first argument, can have the following fields:

| Field | Type | Description |
| --- | --- | --- |
| `pawnType` | string | (optional*) The pawn type to apply the trait to |
| `pilotSkill` | string | (optional*) The pilot skill to associated with this trait |
| `func` | string | (optional*) Function describing when to apply the trait to a unit |
| `icon` | string | (optional) Path to icon - relative to mod, or path to asset in resource.dat - defaults to no icon |
| `icon_glow` | string | (optional) Path to icon - relative to mod, or path to asset in resource.dat - defaults to no icon |
| `icon_offset` | Point | (optional) Offset for icon when displayed on unit - defaults to no offset |
| `desc_title` | string | Displayed description title for trait |
| `desc_text` | string | Displayed description text for trait |

&nbsp;

Adds a trait that will be automatically be updated every time a pawn changes position.

**Note\***: Exactly one of `func`, `pilotSkill` and `pawnType` must be specified. If `func` is specified, `pilotSkill` and `pawnType` will be ignored. Likewise, if `pilotSkill` is specified, `pawnType` will be ignored.

If `func` is specified, the trait will be applied to a pawn if the function provided returns `true` for a pawn. The function will be called any time a pawn changes position, or if the function [update](#update) is manually called.

If `pilotSkill` is specified, the trait will be applied to any pawn that has a pilot with this pilot skill.

If `pawnType` is specified, the trait will be applied to any pawn of this type.

&nbsp;

## `update`

| Argument name | Type | Description |
|---------------|------|-------------|
| `loc` | Point | Point on board to update |

Manually updates the displayed trait on a tile. Useful for traits that can change without pawns changing position.

&nbsp;
