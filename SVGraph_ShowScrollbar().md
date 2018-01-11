Controls the presence of the scrollbar.

	SVGraph_ShowScrollbar(Bool)

## Parameters
#### Bool
> A boolean determining the presence of the scrollbar.
> 
> To include the scrollbar set this parameter to _True_.
> 
> To remove the scrollbar set this parameter to _False_.

## Remarks
Without the scrollbar you can't scroll in the IE object, nor will you have full control over your zoom.

## Example
```AHK
; Hide the scrollbars
Gui, Add, ActiveX, vIE, Shell.Explorer
SVGraph_Attach(IE)
SVGraph_Start()
SVGraph_Chart(700, 365, 40)
SVGraph_ShowScrollbar(False)
```