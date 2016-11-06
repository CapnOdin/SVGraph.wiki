Instructs the _IE object_ to navigate to **SVGraph.html** and waits until it has finished loading.

	SVGraph_Start()

## Remarks
This function can't work prior to setting the _IE object_ using the function *SVGraph_Attach*.

Since all SVGraph functions relies on the _JavaScript_ in **SVGraph.html** except **SVGraph_Attach**, no other SVGraph functions will work prior to calling **SVGraph_Start**.

## Example
	; Attaching an IE object and navigating to SVGraph.html
	Gui, Add, ActiveX, vIE, Shell.Explorer
	SVGraph_Attach(IE)
	SVGraph_Start()
