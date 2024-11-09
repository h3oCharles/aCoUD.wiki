# Circles

Not to be confused with the [circle visual gear](https://www.hedgewars.org/kb/VisualGearTypes#vgtCircle), this library adds a circle that can be manipulated and interacted with in many ways that would otherwise be cumbersome to code from scratch.

To use anything from this library, you need to add the following to the script:
```lua
HedgewarsScriptLoad("/Missions/Campaign/A_Collection_of_Unimaginative_Dreams/Scripts/circles.lua")
```

In the later functions, `gear` as the name of a variable is used confusingly. it refers to the circle tuplet.

## AddCircle(x, y, Radius, LineThickness, Color)

Creates a tuplet of a gear `gtGenericFaller` and visual gear `vgtCircle` at x `x` and y `y` of radius `Radius`, and of thickness `LineThickness`, of color `Color`.

The [generic faller](https://www.hedgewars.org/kb/GearTypes#gtGenericFaller) is invisible, unaffected by gravity, and lasts long enough for you not to worry about it (2.147 billion milliseconds). Because it's a gear (and not a visual gear), functions that target gears can be used, but it'll look like you're targeting a visual gear.

`x`, `y`, `Radius`, `LineThickness` should be integers.

`Color` should be an integer in hex, alpha is supported. (RGBA)

Returns the tuplet as a single variable.

For example, to spawn a circle at the top middle of the map of radius 100, thickness 3, opaque red color, and to be able to manipulate it later:
```lua
ExampleCircle = AddCircle(LAND_WIDTH/2,0,100,3,0xFF0000FF)
```

To refer to each piece individually, use `<circle name>.gear` and `<circle name>.visual` to target each piece, or use the functions below.

## DeleteCircle(gear)

Similar to [DeleteGear(gear)](https://www.hedgewars.org/kb/LuaGears#DeleteGear(gearUid)), this deletes the specified circle.

For example, to delete the circle `ExampleCircle`:
```lua
DeleteCircle(ExampleCircle)
```

## GetCirclePosition(gear)

Similar to [GetGearPosition(gear)](https://www.hedgewars.org/kb/LuaGears#GetGearPosition(gearUid)), this returns the coordinates of a specified circle.

For example, to get the coordinates of a circle `ExampleCircle`:
```lua
x,y = GetCirclePosition(ExampleCircle)
```
## GetCircleX(gear)

Similar to [GetX(gear)](https://www.hedgewars.org/kb/LuaGears#GetX(gearUid)), this returns the X coordinate of a specified circle.

For example, to get the X coordinate of a circle `ExampleCircle`:
```lua
x = GetCircleX(ExampleCircle)
```

## GetCircleY(gear)

Similar to [GetY(gear)](https://www.hedgewars.org/kb/LuaGears#GetY(gearUid)), this returns the Y coordinate of a specified circle.

For example, to get the Y coordinate of a circle `ExampleCircle`:
```lua
y = GetCircleY(ExampleCircle)
```

## SetCirclePosition(gear, x, y)

Similar to [SetGearPosition(gear, x, y)](https://www.hedgewars.org/kb/LuaGears#SetGearPosition(gearUid,_x,_y)), this sets the position of a circle `gear` to coordinates `x` and `y`

For example, to move circle `ExampleCircle` to coordinates `1337,420`:
```lua
SetCirclePosition(ExampleCircle,1337,420)
```

Or, to move circle `ExampleCircle` to `y` 512 without changing the `x` coordinate:
```lua
SetCirclePosition(ExampleCircle,GetCircleX(ExampleCircle),512)
```

## GetCircleColor(gear)

Returns the RGBA color of the circle.

For example, to get the color of a circle `ExampleCircle`:
```lua
Color = GetCircleColor(ExampleCircle)
```

Strangely, this returns the color in DEC format and not in HEX. it's probably calculatable back to HEX, but I'm too inexperienced in math to commit to that.

Here's a sketch script I made to check a color value in dec:
```lua
HedgewarsScriptLoad("/Scripts/generic.lua")
HedgewarsScriptLoad("/Scripts/circles.lua")

function onGameStart()
	ExampleCircle = AddCircle(LAND_WIDTH/2,0,100,3,0xFF0000FF)
	Color = GetCircleColor(ExampleCircle)
	printDebug(Color)
	if Color == 4278190335 then printDebug("It's working.") end
end
```
 
## SetCircleColor(gear, color)

Sets the RGBA color of the specified circle.

For example, to change the color of the circle `ExampleCircle` to 50% transparent pure green:
```lua
SetCircleColor(ExampleCircle,0x0000FF80)
```

## GetCircleRadius(gear)

Returns the radius of a specified circle.

For example, to get the radius of circle `ExampleCircle`:
```lua
Radius = GetCircleRadius(ExampleCircle)
```

I have no idea why I need to use FrameTicks for this.

## SetCircleRadius(gear, radius)

Sets the radius of a specified circle. Because each circle's radius is a variable, this will also affect the functions that get the radius of circles in real time. So in case you want a circle changing its radius in real time, I won't stop you.

for example, to increase circle `ExampleCircle` radius by 100:
```lua
SetCircleRadius(ExampleCircle,GetCircleRadius(ExampleCircle)+100)
```

## SetCircleThickness(gear, thickness)

Sets the thickness of a specified circle. The thickness is capped internally by the engine and this function doesn't consider that.

for example, to change the circle `ExampleCircle` thickness to 3:
```lua
SetCircleThickness(ExampleCircle,3)
```

## GetCircleDebug(gear)

Don't use this, unless you know what you're doing. Returns all known values for the gear and the visual gear of a specified circle.

## GetDistFromGearToGear(gear1, gear2)

Returns the squared distance between two gears. This function isn't limited to using circles. If you want to use circles to check distances, use `<circle name>.gear`.

thx mikade for this code, it was modified slightly because of ~~frustration~~ incompetence

## TestForGearInsideCircle(gear, circle)

Returns `true` if gear `gear` is inside circle `circle`, otherwise returns `false`.

For example, to spam the debug with `a`s when the `CurrentHedgehog` is inside circle `ExampleCircle`:
```lua
function onGameTick20()
     if TestForGearInsideCircle(CurrentHedgehog,ExampleCircle) == true then
          printDebug("a")
     end
end
```

## TestForStateOfGearInsideCircle(gear, circle)

When executed on a loop, calls functions `onGearInsideCircle(gear,circle)` and `onGearOutsideCircle(gear,circle)` when gear `gear` is inside or outside circle `circle` respectively.

Note that unlike `TestForGearInsideCircle`, the result gets called once every time this changes, not every instance of a loop.

I think I should use return true/false for this instead oops

```lua
function onGameTick20()
     TestForStateOfGearInsideCircle(CurrentHedgehog,ExampleCircle)
end

function onGearInsideCircle(gear,circle)
     if gear == CurrentHedgehog and circle == ExampleCircle then
           printDebug("yes")
     end
end

function onGearOutsideCircle(gear,circle)
     if gear == CurrentHedgehog and circle == ExampleCircle then
           printDebug("no")
     end
end
```

## onGearInsideCircle(gear, circle)

This function is called when a gear `gear` is inside circle `circle`. See `TestForStateOfGearInsideCircle(gear, circle)` for more.

## onGearOutsideCircle(gear, circle)

This function is called when a gear `gear` is outside circle `circle`. See `TestForStateOfGearInsideCircle(gear, circle)` for more.