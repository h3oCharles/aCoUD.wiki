# THIS SCRIPT NEEDS A REWRITE, BEWARE!

seems like disabling "One Clan Mode" game flag is allowed in the middle of the game. this completely ruins the entire premise of this script, so it'll be overhauled and its use significantly changed.

```lua
DisableGameFlags(gfOneClanMode)
```

# Finish

this script adds a single function to remotely end the game whenever its needed.

To use anything from this library, you need to add the following to the script:
```lua
HedgewarsScriptLoad("/Missions/Campaign/A_Collection_of_Unimaginative_Dreams/Scripts/finish.lua")
```
the game flag `gfOneClanMode` needs to be enabled as well.
```lua
function onGameInit()
     EnableGameFlags(gfOneClanMode)
end
```

## ConcludeGame(result,silence,special)

Concludes the game in result `result`, whether or not it'll be silent (`silence`) and whether or not something special happened (`special`).

`result`, `silence`, `special` are all `true` or `false`.

`result` set to `true` is a victory, `false` is a failure.

`silence` set to `true` will make the human team not cheer.

if it's a victory and `special` is set to `true`, the human team will say it's a flawless victory.

WIP
* send statistics
* give grin faces to everyone on the clan
* make the enemy grin if losing?

## terminate()

You cheated not only the game, but yourself.

You didn't grow.

You didn't improve.

You took a shortcut and gained nothing.

You experienced a hollow victory.

Nothing was risked and nothing was gained.

It's sad you don't know the difference.