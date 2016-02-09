


# DragPanelExtender ([demo](http://ajaxcontroltoolkit.devexpress.com/DragPanel/DragPanel.aspx))

 This extender attaches the stock floatingBehavior to the panel and is an example of wrapping the existing behavior with an extender. On being attached to the panel, a user can then drag that panel around the browser rendering surface using the mouse. 



## Properties

| Name | Description |
| --- | --- |
| DragHandleID |  The server ID of a control that will serve as a handle for this drag operation. When a user clicks and drags this control, the associated panel will be moved as well.  |


## Client properties

**handle**

 Handles to drag the panel around. 

_Getter name:_ get_handle()

_Setter name:_ set_handle(value)



**location**

 Defines the location of an element being dragged. 

_Getter name:_ get_location()

_Setter name:_ set_location(value)



## Client events

**move**

 Move event handler. 

_Add event handler method:_ add_move(handler)

_Remove event handler method:_ remove_move(handler)
