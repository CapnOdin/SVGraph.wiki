Controls the presence of the scrollbar.

	SVGraph_ShowScrollbar(Bool)

## Parameters
#### Par Name
> A boolean determining the presence of the scrollbar.

> To include the scrollbar set this parameter to True.

> To remove the scrollbar set this parameter to False.

## Remarks
Without the scrollbar you can't scroll in the IE object, nor will you have full control over your zoom.

## Example
	; Hide the scrollbars
	Gui, Add, ActiveX, vIE, Shell.Explorer
	SVGraph_Attach(IE)
	SVGraph_Start()
	SVGraph_Chart(700, 365, 40)
	SVGraph_ShowScrollbar(False)
