# Table of Contents

* [tutorialTips](#tutorialTips)
	* [add](#add)
	* [reset](#reset)
	* [resetAll](#resetAll)
	* [trigger](#trigger)

&nbsp;

# `tutorialTips`

A library providing functions to add and trigger tutorial tips. Tips can be triggered only once (either globally, or by profile if profile specific configuration is enabled in mod loader configuration), unless reset by [reset](#reset) or [resetAll](#resetAll).

Note: Each mod using this library must each have their unique instance of it.

&nbsp;

## `add`

| Argument name | Type | Description |
|---------------|------|-------------|
| `self` | table | tutorialTips itself |
| `tip` | table | a table describing the tutorial tip |

The `tip` object, passed as first argument, can have the following fields:

| Field | Type | Description |
| --- | --- | --- |
| `id` | string | id of tutorial tip - unique to your mod |
| `title` | string | description title of tutorial tip |
| `text` | Point | description text of tutorial tip |

Adds a tutorial tip that can be triggered exactly once with [trigger](#trigger).

&nbsp;

## `reset`

| Argument name | Type | Description |
|---------------|------|-------------|
| `self` | table | tutorialTips itself |
| `id` | string | id of tutorial tip you want to reset |

Resets the tutorial tip, so it can be triggered again.

&nbsp;

## `resetAll`

| Argument name | Type | Description |
|---------------|------|-------------|
| `self` | table | tutorialTips itself |

Resets every tutorial tip added by your mod, so you can trigger them again.

&nbsp;

## `trigger`

| Argument name | Type | Description |
|---------------|------|-------------|
| `self` | table | tutorialTips itself |
| `id` | string | id of tutorial tip you want to trigger |
| `loc` | Point | the tile you want the tutorial tip to point at |

Triggers tutorial tip with the specified id at the specified location; displaying the tip's title and text until the player dismisses the tip.

Additional calls to [trigger](#trigger) does nothing until [reset](#reset) or [resetAll](#resetAll) is used on this tutorial tip.

&nbsp;
