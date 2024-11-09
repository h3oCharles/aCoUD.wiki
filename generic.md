# Generic

this library adds a bunch of generic things that didn't fit anywhere else. This may or may not change in the future.

To use anything from this library, you need to add the following to the script:
```lua
HedgewarsScriptLoad("/Missions/Campaign/A_Collection_of_Unimaginative_Dreams/Scripts/generic.lua")
```

## printDebug(message)

Prints `message` to both console and chat. Primarily used for debugging purposes. Note the in-game command `/lua` for in-game lua parsing.

There are plenty of examples of this function being used in missions, example scripts, and libraries.

## SetBoom(gear,Boom)

Sets Boom `boom` of gear `gear`, because cba writing a bunch of `nil`s just to change the power of a weapon.

```lua
function onGearAdd(gear)
     if GetGearType(gear) == gtAirBomb then
          SetBoom(gear,50)
     end
end
```

## CutsceneTriggered()

Shows a colored event text with a sound to indicate cutscene conditions being met. This is usually used as an audiovisual cue for an event.

```lua
function doReinforcements()
	CutsceneTriggered()
	triggered = CurrentHedgehog
	cutsceneAllies = true
end
```
