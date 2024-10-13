# Circles

not to be confused with the circle visual gear, this circle can be manipulated and interacted with in many ways that would otherwise be cumbersome to code from scratch

to use anything from this library, you need to add this to the script:
```lua
HedgewarsScriptLoad("/Scripts/circles.lua")
```

in the later functions, `gear` as the name of a variable is used confusingly. it refers to the circle tuplet.

## AddCircle(x, y, Radius, LineThickness, Color)

Creates a tuplet of a gear `gtGenericFaller` and visual gear `vgtCircle` at x `x` and y `y` of radius `Radius`, and of thickness `LineThickness`, of color `Color`.

the generic faller is invisible, unaffected by gravity, and lasts long enough for you not to worry about it (2.147 billion milliseconds). Because it's a gear (and not a visual gear), functions that target gears can be used, but it'll look like you're targeting a visual gear.

`x`, `y`, `Radius`, `LineThickness` should be integers.

`Color` should be an integer in hex, alpha is supported. (RGBA)

returns the tuplet as a single variable.

for example, to spawn a circle at the top middle of the map of radius 100, thickness 3, opaque red color, and to be able to manipulate it later:
```lua
ExampleCircle = AddCircle(LAND_WIDTH/2,0,100,3,0xFF0000FF)
```

to refer to each piece individually, use `<circle name>.gear` and `<circle name>.visual` to target each piece, or use the functions below.

## DeleteCircle(gear)

Deletes the specified circle.

for example, to delete the circle `ExampleCircle`:
```lua
DeleteCircle(ExampleCircle)
```

## GetCirclePosition(gear)

similar to GetGearPosition(gear), returns the coordinates of a specified circle.

for example, to get the coordinates of a circle `ExampleCircle`:
```lua
x,y = GetCirclePosition(ExampleCircle)
```
## GetCircleX(gear)

similar to GetX(gear), returns the X coordinate of a specified circle.

for example, to get the X coordinate of a circle `ExampleCircle`:
```lua
x = GetCircleX(ExampleCircle)
```

## GetCircleY(gear)

similar to GetY(gear), returns the Y coordinate of a specified circle.

for example, to get the Y coordinate of a circle `ExampleCircle`:
```lua
y = GetCircleY(ExampleCircle)
```

## SetCirclePosition(gear, x, y)

similar to SetGearPosition(gear, x, y), this sets the position of circle `gear` to coordinates `x,y`

for example, to move circle `ExampleCircle` to coordinates `1337,420`:
```lua
SetCirclePosition(ExampleCircle,1337,420)
```

or, to move circle `ExampleCircle` to `y` 512 without changing the `x` coordinate:
```lua
SetCirclePosition(ExampleCircle,GetCircleX(ExampleCircle),512)
```

## GetCircleColor(gear)

Returns the RGBA color of the circle.

for example, to get the color of a circle `ExampleCircle`:
```lua
Color = GetCircleColor(ExampleCircle)
```

Strangely, it returns the color in decimal format and not in hex. it's probably calculatable back to hex, but I'm too inexperienced in math to commit to that.

here's a sketch script I made to check a color value in dec:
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
## GetCircleRadius(gear)
## SetCircleRadius(gear, radius)
## SetCircleThickness(gear, thickness)
## GetCircleDebug(gear)
## GetDistFromGearToGear(gear1, gear2)
## TestForGearInsideCircle(gear, circle)
## TestForStateOfGearInsideCircle(gear, circle)

## onGearInsideCircle(gear, circle)
## onGearOutsideCircle(gear, circle)






