# Plane

This library will be used for missions that feature the RC Plane. Its main feature is the display of fuel (in percentage) and amount of rockets remaining.

To use anything from this library, you need to add the following to the script:
```lua
HedgewarsScriptLoad("/Missions/Campaign/A_Collection_of_Unimaginative_Dreams/Scripts/plane.lua")
```
the libraries `generic` and Hedgewars' `Tracker` need to be loaded too.
```lua
HedgewarsScriptLoad("/Missions/Campaign/A_Collection_of_Unimaginative_Dreams/Scripts/generic.lua")
HedgewarsScriptLoad("/Scripts/Tracker.lua")
```

## planeInterface(gear)

Shouldn't be run inside a script. Displays the fuel and ammo that the RC Plane contains as a caption.

## Note

~~if this script is loaded, the RC Plane and the Air Bomb's powers are buffed. the RC Plane's `Boom` is 75 (similar to dynamite), and Air Bomb's `Boom` is 50 (similar to a Bazooka/Grenade). I should probably comment that out.~~ It's commented out now

WIP
* crates that give ammo and fuel
* contents of crates should still boost the plane before it gets used
* cleaner way for ammo and fuel crates to spawn