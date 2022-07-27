# Table of Contents

* [DetectDeployment](#DetectDeployment)
	* [getDeployed](#getDeployed)
	* [getRemaining](#getRemaining)
	* [getSelected](#getSelected)
	* [isDeploymentPhase](#isDeploymentPhase)
	* [isLandingPhase](#isLandingPhase)
	* [events](#events)
		* [onDeploymentPhaseEnd](#onDeploymentPhaseEnd)
		* [onDeploymentPhaseStart](#onDeploymentPhaseStart)
		* [onLandingPhaseStart](#onLandingPhaseStart)
		* [onPawnDeployed](#onPawnDeployed)
		* [onPawnLanded](#onPawnLanded)
		* [onPawnLanding](#onPawnLanding)
		* [onPawnSelected](#onPawnSelected)
		* [onPawnUndeployed](#onPawnUndeployed)
		* [onPawnUnselected](#onPawnUnselected)

&nbsp;

# `DetectDeployment`

A library providing methods and events to get information about the deployment phase.

&nbsp;

## `getDeployed`

- `table of number` &nbsp; `DetectDeployment:getDeployed()`

Returns a table of unit id's of the deployed units, not currently selected or in the remaining unit pool.

&nbsp;

## `getRemaining`

- `table of number` &nbsp; `DetectDeployment:getRemaining()`

Returns a table of unit id's of the remaining units, not currently selected or deployed.

&nbsp;

## `getSelected`

- `number` &nbsp; `DetectDeployment:getSelected()`

Returns the unit id of the unit in the cursor that currently ready to be deployed. If there is no unit to deploy, or if called anytime other than during the deployment phase, this method will return `nil`.

&nbsp;

## `isDeploymentPhase`

- `boolean` &nbsp; `DetectDeployment:isDeploymentPhase()`

Returns `true` if called during the deployment phase, or `false` if called anywhere else. The deployment phase is considered to last from the player is allowed to start placing mechs, until the last mech has landed.

&nbsp;

## `isLandingPhase`

- `boolean` &nbsp; `DetectDeployment:isLandingPhase()`

Returns `true` if called during the landing phase, or `false` if called anywhere else. The landing phase is considered to last from the first mech begins descending, until the last mech has landed.

&nbsp;

# events

DetectDeployment tracks state changes during the deployment phase. The events described on this page are accessed in `DetectDeployment.events`, and can be subscribed to by any mod using DetectDeployment. Every subscriber will be called when the individual events are dispatched.

&nbsp;

## `onDeploymentPhaseEnd`

Dispatched when the deployment phase end.

&nbsp;

Handler function signature:
- `void` &nbsp; `handler()`

Example:
```lua
local handler = function()
	LOG("onDeploymentPhaseEnd")
end

DetectDeployment.events.onDeploymentPhaseEnd:subscribe(handler)
```

&nbsp;

## `onDeploymentPhaseStart`

Dispatched when the deployment phase starts.

&nbsp;

Handler function signature:
- `void` &nbsp; `handler()`

Example:
```lua
local handler = function()
	LOG("onDeploymentPhaseStart")
end

DetectDeployment.events.onDeploymentPhaseStart:subscribe(handler)
```

&nbsp;

## `onLandingPhaseStart`

Dispatched when the landing phase starts.

&nbsp;

Handler function signature:
- `void` &nbsp; `handler()`

Example:
```lua
local handler = function()
	LOG("onLandingPhaseStart")
end

DetectDeployment.events.onLandingPhaseStart:subscribe(handler)
```

&nbsp;

## `onPawnDeployed`

Dispatched when a unit is deployed.

&nbsp;

Handler function signature:
- `void` &nbsp; `handler(int pawnId)`

Example:
```lua
local handler = function(pawnId)
	LOGF("%s Deployed", Board:GetPawn(pawnId):GetType())
end

DetectDeployment.events.onPawnDeployed:subscribe(handler)
```

&nbsp;

## `onPawnLanded`

Dispatched when a unit lands.

&nbsp;

Handler function signature:
- `void` &nbsp; `handler(int pawnId)`

Example:
```lua
local handler = function(pawnId)
	LOGF("%s Landed", Board:GetPawn(pawnId):GetType())
end

DetectDeployment.events.onPawnLanded:subscribe(handler)
```

&nbsp;

## `onPawnLanding`

Dispatched when a unit begins landing.

&nbsp;

Handler function signature:
- `void` &nbsp; `handler(int pawnId)`

Example:
```lua
local handler = function(pawnId)
	LOGF("%s Landing", Board:GetPawn(pawnId):GetType())
end

DetectDeployment.events.onPawnLanding:subscribe(handler)
```

&nbsp;

## `onPawnSelected`

Dispatched when a unit is selected for deployment.

_**NOTE**: Selected for deployment is different from a unit actually being selected._

&nbsp;

Handler function signature:
- `void` &nbsp; `handler(int pawnId)`

Example:
```lua
local handler = function(pawnId)
	LOGF("%s Selected", Board:GetPawn(pawnId_curr):GetType())
end

DetectDeployment.events.onPawnSelected:subscribe(handler)
```

&nbsp;

## `onPawnUndeployed`

Dispatched when a unit is no longer deployed.

&nbsp;

Handler function signature:
- `void` &nbsp; `handler(int pawnId)`

Example:
```lua
local handler = function(pawnId)
	LOGF("%s Undeployed", Board:GetPawn(pawnId):GetType())
end

DetectDeployment.events.onPawnUndeployed:subscribe(handler)
```

&nbsp;

## `onPawnUnselected`

Dispatched when a unit is unselected for deployment.

_**NOTE**: Selected for deployment is different from a unit actually being selected._

&nbsp;

Handler function signature:
- `void` &nbsp; `handler(int pawnId)`

Example:
```lua
local handler = function(pawnId)
	LOGF("%s Unselected", Board:GetPawn(pawnId):GetType())
end

DetectDeployment.events.onPawnUnselected:subscribe(handler)
```

&nbsp;
