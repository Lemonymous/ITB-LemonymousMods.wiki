# Table of Contents

* [globals](#globals)
	* [new](#new)
	* [rem](#rem)

&nbsp;

# `globals`

A library providing a way to create and access globals variables dynamically.

To use it, call [globals:new()](#new) to get a `personalIndex` which you can use to access a global variable that nobody else uses.

Access your personal global variable with `globals[personalIndex]`.

Example:
```lua
-- Create a new global index:
local myGlobalIndex = globals:new()

-- Set my personal global variable:
globals[myGlobalIndex] = "myGlobalContent"

-- Get my personal global variable:
LOG(globals[myGlobalIndex])

-- Remove my personal global index:
globals:rem(myGlobalIndex)
```

&nbsp;

## `new`

| Argument name | Type | Description |
|---------------|------|-------------|
| `self` | table | [globals](#globals) library itself |

Returns a unique personal index, which you can use to access your personal global variable in [globals](#globals).

&nbsp;

## `rem`

| Argument name | Type | Description |
|---------------|------|-------------|
| `self` | table | [globals](#globals) library itself |
| `personalIndex` | number | your personal index you don't need to use anymore |

Frees up your personal index for others to use. You can no longer ensure the global variable at your personal index remains untouched by others anymore.

&nbsp;
