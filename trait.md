# Table of Contents

* [trait](#trait)
	* [add](#add)
	* [update](#update)
	* [getCurrentPaletteOrder](#getCurrentPaletteOrder)
	* [getDefaultPaletteOrder](#getDefaultPaletteOrder)
	* [getPalette](#getPalette)
	* [getPaletteImageOffset](#getPaletteImageOffset)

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
| `icon` | string | Path to icon - relative to mod, or path to asset in resource.dat |
| `icon_offset` | Point | Offset for icon when displayed on unit |
| `desc_title` | string | Displayed description title for trait |
| `desc_text` | string | Displayed description text for trait |

Adds a trait that will be automatically be updated every time a pawn changes position.

&nbsp;

## `update`

| Argument name | Type | Description |
|---------------|------|-------------|
| `loc` | Point | Point on board to update |

Manually updates the displayed trait on a tile. Useful for traits that can change without pawns changing position.

&nbsp;
