# Count Hogs

this library counts how many player's hedgehogs and enemy hedgehogs are on the map.

To use anything from this library, you need to add the following to the script:
```lua
HedgewarsScriptLoad("/Missions/Campaign/A_Collection_of_Unimaginative_Dreams/Scripts/counthogs.lua")
```
the libraries `finish` and Hedgewars' `Tracker` are needed to be loaded too.
```lua
HedgewarsScriptLoad("/Missions/Campaign/A_Collection_of_Unimaginative_Dreams/Scripts/finish.lua")
HedgewarsScriptLoad("/Scripts/Tracker.lua")
```
it is assumed that:
* the player's team is `PlayerTeam`, see [AddTeam](https://www.hedgewars.org/kb/LuaGameplay#AddTeam(teamname,_color,_grave,_fort,_voicepack,_flag))
* the first hedgehog of the player team is `player[1]`
* the first hedgehog of the enemy team is `enemy[1]`
* there are only 2 clans on the map - the player, and the enemies.
```lua
PlayerTeam,PlayerIndex = AddMissionTeam(-1)
player[1] = AddMissionHog(100)

EnemyTeam,EnemyIndex = AddTeam(loc("Enemy"), -2, "Simple", "Plane", "Default_qau", "hedgewars")
enemy[1] = AddHog(loc("Hedgehog 1"), 3, 100, "NoHat")
```

## playerHogs

this number is how many hedgehogs the player has remaining. If it's 0, the game concludes with a failure. With the engine's limitation, the number's range is 0-8 inclusive.

## enemyHogs

this number is how many hedgehogs the enemy has remaining. Note that this counts every hog from the enemy, meaning you can have more than 1 team's worth of enemies on the map.

## CountHogs()

this function counts up player's and enemy hedgehogs. this should be called on `onGameStart()`

```lua
function onGameStart() CountHogs() end
```

## UpdateCounts()

this function updates the two counts when a hog is gone. Note that the Resurrector isn't compatible with this (yet?). this should be called on `onGearDelete()`, but I might've encountered a bug while writing this script, so here's the whole code snippet of how that should look like.

```lua
function onGearDelete(gear)
	if GetGearType(gear) == gtHedgehog then
		trackDeletion(gear)
		clan = GetHogClan(gear)
		isHogFromPlayerTeam = GetHogTeamName(gear) == PlayerTeam
		UpdateCounts()
	end
end
```