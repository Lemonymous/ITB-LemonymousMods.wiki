# Table of Contents

* [EventifyModApiExtHooks](#EventifyModApiExtHooks)

&nbsp;

# `EventifyModApiExtHooks`

A module adding most [modApiExt hooks](https://github.com/kartoFlane/ITB-ModUtils/blob/master/hooks.md) as events to the mod loader's [modApi.events](https://github.com/kartoFlane/ITB-ModLoader/wiki/events).

The excluded events already exist as a [mod loader event](https://github.com/kartoFlane/ITB-ModLoader/wiki/Mod-Loader-Hooks) (its hooks can also be written as events), or have a more accurate [LApi event](https://github.com/Lemonymous/ITB-LApi/wiki/Events) with the same name.

| Excluded Event | Added by |
| - | - |
| onTileHighlighted | LApi |
| onTileUnhighlighted | LApi |
| onPawnSelected | Mod loader |
| onTipImageShown | Mod loader |
| onTipImageHidden | Mod loader |

&nbsp;

A global variable of the same name (`EventifyModApiExtHooks`) will also be created, keeping track of versioning of this module.

Requires [modApiExt](https://github.com/kartoFlane/ITB-ModUtils) being initialized first.

&nbsp;

All hooks converted to events will follow the same pattern, and while the following list of hooks exists in `modApiExt`, their event counterparts will be added to `modApi.events`.

| Hook | Event |
| - | - |
| addResetTurnHook | onResetTurn |
| addGameLoadedHook | onGameLoaded |
| addTileHighlightedHook | _Excluded_ |
| addTileUnhighlightedHook | _Excluded_ |
| addPawnTrackedHook | onPawnTracked |
| addPawnUntrackedHook | onPawnUntracked |
| addPawnPositionChangedHook | onPawnPositionChanged |
| addPawnUndoMoveHook | onUndoMove |
| addPawnSelectedHook | _Excluded_ |
| addPawnDeslectedHook | onPawnDeselected |
| addPawnDamagedHook | onPawnDamaged |
| addPawnHealedHook | onPawnHealed |
| addPawnKilledHook | onPawnKilled |
| addPawnRevivedHook | onPawnRevived |
| addPawnIsFireHook | onPawnIsFire |
| addPawnIsAcidHook | onPawnIdAcid |
| addPawnIsFrozenHook | onPawnIsFrozen |
| addPawnIsGrappledHook | onPawnIsGrappled |
| addPawnIsShieldedHook | onPawnIsShielded |
| addVekMoveStartHook | onVekMoveStart |
| addVekMoveEndHook | onVekMoveEnd |
| addBuildingDestroyedHook | onBuildingDestroyed |
| addSkillStartHook | onSkillStart |
| addSkillEndHook | onSkillEnd |
| addQueuedSkillStartHook | onQueuedSkillStart |
| addQueuedSkillEndHook | onQueuedSkillEnd |
| addSkillBuildHook | onSkillBuild |
| addQueuedSkillEndHook | onQueuedSkillEnd |
| addTipImageShownHook | _Excluded_ |
| addTipImageHiddenHook | _Excluded_ |
| addPodDetectedHook | onPodDetected |
| addPodLandedHook | onPodLanded |
| addPodTrampledHook | onPodTrampled |
| addPodDestroyedHook | onPodDestroyed |
| addPodCollectedHook | onPodCollected |
| addMostRecentResolvedHook | onMostRecentResolved |

&nbsp;

Aparts from now being events instead of hooks ([difference between hook and event](https://github.com/kartoFlane/ITB-ModLoader/wiki/Event-system#Event)), their usage will be exactly the same as their hook counterparts. See [ModApiExt hook documentation](https://github.com/kartoFlane/ITB-ModUtils/blob/master/hooks.md) for function signatures, and [event system](https://github.com/kartoFlane/ITB-ModLoader/wiki/Event-system) for how to write events.

&nbsp;

Example:
```lua
local function HOOK_onPawnPositionChanged()
	LOG("HOOK ---------- ON PAWN POSITION CHANGED")
end

local function EVENT_onPawnPositionChanged()
	LOG("EVENT ---------- ON PAWN POSITION CHANGED")
end

local function EVENT_onModsLoaded()
	LOG("EVENT ---------- ON MODS LOADED")

	-- A hook must be re-added every time the game loads,
	-- because modApiExt clears all hooks on each load.
	modApiExt:addPawnPositionChangedHook(HOOK_onPawnPositionChanged)
end

-- Contrarily, an events will, once subscribed, remain until
-- it is unsubscribed.
modApi.events.onModsLoaded:subscribe(EVENT_onModsLoaded)
modApi.events.onPawnPositionChanged:subscribe(EVENT_onPawnPositionChanged)
```

&nbsp;
