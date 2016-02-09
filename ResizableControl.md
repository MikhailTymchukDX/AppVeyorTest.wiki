


# ResizableControlExtender ([demo](http://ajaxcontroltoolkit.devexpress.com/ResizableControl/ResizableControl.aspx))

 ResizableControl is an extender that is attached to any element on a web page and allows a user to resize that control with a handle attached to the lower-right corner of the control. 



## Properties

| Name | Description |
| --- | --- |
| HandleCssClass |  The name of the CSS class to apply to the resize handle  |
| HandleOffsetX |  X-Offset to apply to the location of the resize handle  |
| HandleOffsetY |  Y-Offset to apply to the location of the resize handle  |
| MaximumHeight |  Maximum height of the resizable element  |
| MaximumWidth |  Maximum width of the resizable element  |
| MinimumHeight |  Minimum height of the resizable element  |
| MinimumWidth |  Minimum width of the resizable element  |
| OnClientResize |  Fires when the element has been resized  |
| OnClientResizeBegin |  Fires when resizing the element starts  |
| OnClientResizing |  Fires on resizing the elemen  |
| ResizableCssClass |  The name of the CSS class to apply to the element when resizing  |
| Size |  Size of the target  |


## Client properties

**handleCssClass**

 The name of the CSS class to apply to the resize handle 

_Getter name:_ get_handleCssClass()

_Setter name:_ set_handleCssClass(value)



**handleOffsetX**

 X-Offset to apply to the location of the resize handle 

_Getter name:_ get_handleOffsetX()

_Setter name:_ set_handleOffsetX(value)



**handleOffsetY**

 Y-Offset to apply to the location of the resize handle 

_Getter name:_ get_handleOffsetY()

_Setter name:_ set_handleOffsetY(value)



**maximumHeight**

 Maximum height of the resizable element 

_Getter name:_ get_maximumHeight()

_Setter name:_ set_maximumHeight(value)



**maximumWidth**

 Maximum width of the resizable element 

_Getter name:_ get_maximumWidth()

_Setter name:_ set_maximumWidth(value)



**minimumHeight**

 Minimum height of the resizable element 

_Getter name:_ get_minimumHeight()

_Setter name:_ set_minimumHeight(value)



**minimumWidth**

 Minimum width of the resizable element 

_Getter name:_ get_minimumWidth()

_Setter name:_ set_minimumWidth(value)



**resize**

 The Resize event handler 

_Getter name:_ get_resize()

_Setter name:_ set_resize(value)



**resizeBegin**

 The ResizeBegin event handler 

_Getter name:_ get_resizeBegin()

_Setter name:_ set_resizeBegin(value)



**resizing**

 The Resizing event handler 

_Getter name:_ get_resizing()

_Setter name:_ set_resizing(value)



**size**

 Size of the target (of the form {width, height}) 

_Getter name:_ get_size()

_Setter name:_ set_size(value)



## Client events

**resize**

 Fires when the element has been resized 

_Add event handler method:_ add_resize(handler)

_Remove event handler method:_ remove_resize(handler)

_Raise event method:_ raise_resize()



**resizeBegin**

 Fires when the element starts being resized 

_Add event handler method:_ add_resizeBegin(handler)

_Remove event handler method:_ remove_resizeBegin(handler)

_Raise event method:_ raise_resizeBegin()



**resizing**

 Fires as the element is being resized 

_Add event handler method:_ add_resizing(handler)

_Remove event handler method:_ remove_resizing(handler)

_Raise event method:_ raise_resizing()
