# Circles

not to be confused with the circle visual gear, this circle can be manipulated and interacted with in many ways that would otherwise be cumbersome to code from scratch

## AddCircle(x, y, Radius, LineThickness, Color)

Creates a tuplet of a gear `gtGenericFaller` and visual gear `vgtCircle` at x `x` and y `y` of radius `Radius`, and of thickness `LineThickness`, of color `Color`

the generic faller is invisible, unaffected by gravity, and lasts long enough for you to not worry about it (2.147bil milliseconds). Because it's a gear (and not a visual gear), functions that target gears can be used on it.

`x`, `y`, `Radius`, `LineThickness` should be integers.

`Color` should be an integer in hex, alpha is supported.

returns the tuplet as a single variable.

for example, to spawn a circle at the top middle of the map of radius 100, thickness 3, and opaque red color:
```
ExampleCircle = AddCircle(LAND_WIDTH/2,0,100,3,0xFF0000FF)
```

to refer to them individually, use `<circle name>.gear` and `<circle name>.visual` to target each piece

## DeleteCircle(gear)

Deletes the specified circle.

for example, to delete the circle `ExampleCircle`:
```
DeleteCircle(ExampleCircle)
```

## GetCirclePosition(gear)

similar to GetGearPosition(gear), gets the coordinates of a specified circle

for example, to get the coordinates of circle `ExampleCircle`:
```
x,y = GetCirclePosition(ExampleCircle)
```