Draws a circle for each of a set of points.

	SVGraph_ScatterPlot(LstX, LstY [, Colour, Size, Opacity, ScaleAxes, Group])

## Parameters
#### LstX
> A list of the x-coordinates to be plotted in pairs with the y-coordinates from _LstY_.

#### LstY
> A list of the y-coordinates to be plotted in pairs with the x-coordinates from _LstX_.

#### Colour
> The colour of the circles, supports HTML [Color Names](http://www.w3schools.com/cssref/css_colors.asp) or [Color Values](http://www.w3schools.com/cssref/css_colors_legal.asp). e.g. "lightgrey" or "#FF00FF".

#### Size
> The radius of the circles, as a number followed by an optional [Unit](http://www.w3schools.com/cssref/css_units.asp) e.g. **3** or **"5mm"**.
> 
> *Note*: If the unit is included there should be no space between the number and the unit.

#### Opacity
> A value in the range [0, 1], where **0** is fully transparent and **1** is fully opaque.

#### ScaleAxes
> A boolean determining whether or not to scale the axes to _LstX_ and _LstY_.

#### Group
> The group to add the circles to.
> 
> *Note*: This is not intended to be used yet, but was needed in the ScatterImage function from **SVGraph test.ahk**.

## Remarks
.

## Example
Scatter plot generated using the function **ScatterImage()** in **SVGraph test.ahk**.
![AHK scatter plot](https://github.com/CapnOdin/SVGraph/blob/master/Documentation/img/Scatter%20Plot%20AHK.png)