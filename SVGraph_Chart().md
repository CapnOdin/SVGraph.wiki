Instantiates the JS Chart object that most other SVGraph functions manipulates.

	SVGraph_Chart(Width, Height [, Margin])

## Parameters
#### Width
> The width of the SVG element in pixels.

#### Height
> The height of the SVG element in pixels.

#### Margin
> The margin of the SVG element in pixels.
> 
> *Note*: To set the margin at the _top_, _bottom_, _right_ and _left_ independently see *SVGraph_UpdateChart*.

## Remarks
This function is required to have been called prior to manipulation the axes and plots.

## Example
```AHK
; Instantiating the Chart object
Gui, Add, ActiveX, vIE, Shell.Explorer
SVGraph_Attach(IE)
SVGraph_Start()
SVGraph_Chart(Width := 700, Height := 365, Margin := 40)
```