# Table of Contents

* [switch](#switch)
* [case](#case)

&nbsp;

# `switch`

A library giving the ability to create code with switch-like statements.

The library returns a single function with the following arguments:

| Argument name | Type | Description |
|---------------|------|-------------|
| `funcs` | table | a table of functions |

Example:
```lua
local switch = require(path.."switch")

local mySwitch = switch{
	[1] = function(x)
		return x ..": this is case number one"
	end,
	[2] = function(x)
		return x ..": this is case number two"
	end,
	default = function(x)
		return x ..": this is the default case"
	end
}
```

Returns a switch object with a single function: [case](#case)

## `case`

This function takes one argument, and calls that function in the switch object; or the `default` function if no such function exists.

Example:
```lua
LOG(mySwitch:case(1))
-- prints "1: this is case number one"
LOG(mySwitch:case(3))
-- prints "3: this is the default case"
```

&nbsp;
