Updates the dimensions of the JS Chart object that was created by calling SVGraph_Chart.

	SVGraph_UpdateChart([Width, Height, Margin])

## Parameters
#### Width
> The width of the SVG element in pixels.
> 
> *Note*: If left blank the value will remain unchanged.

#### Height
> The height of the SVG element in pixels.
> 
> *Note*: If left blank the value will remain unchanged.

#### Margin
> The margin of the SVG element in pixels.
> 
> Alternatively: To set the margin at the _top_, _bottom_, _right_ and _left_ independently, set it to a string with the format **"{**_top_: _margin_, _left_: _margin_, _bottom_: _margin_, _right_: _margin_**}"**, where _margin_ is a number of pixels.
> 
> *Note*: If left blank the value will remain unchanged.

## Remarks
When using the alternate margin option all of _top_, _bottom_, _left_ and _right_ must have values.

## Example
```AHK
; Swabbing the dimensions of the Chart follow by changing the top and bottom margin.
Gui, Add, ActiveX, vIE, Shell.Explorer
SVGraph_Attach(IE)
SVGraph_Start()
SVGraph_Chart(700, 365, 40)
SVGraph_UpdateChart(365, 700)
SVGraph_UpdateChart(, , "{top: 100, left: 40, bottom: 100, right: 40}")
```