# Table of Contents

* [shop](#shop)
	* [addWeapon](#addWeapon)

&nbsp;

# `shop`

A library providing a function to add weapons to the in-game shop, while also adding options to your mod which lets users toggle whether the weapons will be added to the shop.

&nbsp;

## `addWeapon`

| Argument name | Type | Description |
|---------------|------|-------------|
| `self` | table | the shop library itself |
| `weapon` | table | a table describing the weapon being added |

The `weapon` object, passed as first argument, can have the following fields:

| Field | Type | Description |
| --- | --- | --- |
| `id` | string | the id of the weapon being added |
| `name` | string | (optional) name of the weapon being added - defaults to the `Name` field for the weapon |
| `desc` | string | (optional) description of the weapon being added - defaults to the `Description` field for the weapon |
| `default` | table | (optional) default option table - defaults to `{ enabled = true }` |

Adds a weapon as an option in your mod, which if enabled adds the weapon to the in-game shop.

&nbsp;
