# Circles

not to be confused with the circle visual gear, this circle can be manipulated and interacted with in many ways that would otherwise be cumbersome to code from scratch

in the later functions, `gear` as the name of a variable is used confusingly. it refers to the circle tuplet.

## AddCircle(x, y, Radius, LineThickness, Color)

Creates a tuplet of a gear `gtGenericFaller` and visual gear `vgtCircle` at x `x` and y `y` of radius `Radius`, and of thickness `LineThickness`, of color `Color`.

the generic faller is invisible, unaffected by gravity, and lasts long enough for you not to worry about it (2.147 billion milliseconds). Because it's a gear (and not a visual gear), functions that target gears can be used, but it'll look like you're targeting a visual gear.

`x`, `y`, `Radius`, `LineThickness` should be integers.

`Color` should be an integer in hex, alpha is supported.

returns the tuplet as a single variable.

for example, to spawn a circle at the top middle of the map of radius 100, thickness 3, opaque red color, and to be able to manipulate it later:
```
ExampleCircle = AddCircle(LAND_WIDTH/2,0,100,3,0xFF0000FF)
```

to refer to each piece individually, use `<circle name>.gear` and `<circle name>.visual` to target each piece, or use the functions below.

## DeleteCircle(gear)

Deletes the specified circle.

for example, to delete the circle `ExampleCircle`:
```
DeleteCircle(ExampleCircle)
```

## GetCirclePosition(gear)

similar to GetGearPosition(gear), this gets the coordinates of a specified circle.

for example, to get the coordinates of a circle `ExampleCircle`:
```
x,y = GetCirclePosition(ExampleCircle)
```
## GetCircleX(gear)

similar to GetX(gear), this gets the X coordinate of a specified circle.

for example, to get the X coordinate of a circle `ExampleCircle`:
```
x = GetCircleX(ExampleCircle)
```

## GetCircleY(gear)

similar to GetY(gear), this gets the Y coordinate of a specified circle.

for example, to get the Y coordinate of a circle `ExampleCircle`:
```
x = GetCircleY(ExampleCircle)
```

## SetCirclePosition(gear, x, y)
## GetCircleColor(gear)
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






