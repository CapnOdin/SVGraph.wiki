Draws a legend with text followed by a colour.

	SVGraph_MakeLegend([Data, Colour])

## Parameters
#### Data
> A list of the text in the legend.

#### Colour
> A list of colours corresponding to the text, supports HTML [Color Names](http://www.w3schools.com/cssref/css_colors.asp) or [Color Values](http://www.w3schools.com/cssref/css_colors_legal.asp). e.g. "lightgrey" or "#FF00FF".
> 
> *Note*: If left blank, a colour will be generated for each entry in the _Data_ parameter.

## Remarks
To hide the legend call the function without parameters.

The legend is draggable.

## Example
```AHK
; Constructing Legend
SVGraph_Chart(width := 100, height := 100, margin := 40)
SVGraph_MakeLegend(["A","B","C"],["#ff0000","#00ff00","#0000ff"])
```
![Plot along the x-axis](https://github.com/CapnOdin/SVGraph/blob/master/Documentation/img/Legend1.png)