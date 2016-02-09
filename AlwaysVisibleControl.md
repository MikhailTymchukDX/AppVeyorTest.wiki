


# AlwaysVisibleControlExtender ([demo](http://ajaxcontroltoolkit.devexpress.com/AlwaysVisibleControl/AlwaysVisibleControl.aspx))

 An extender used to add constant visibility to an ASP.NET control. The control that is extended then always moves to a fixed position in the page regardless of how the body is resized or scrolled. 



## Properties

| Name | Description |
| --- | --- |
| HorizontalOffset |  A distance to the horizontal edge of the browser in pixels from the same side of the target control. The default is 0. |
| horizontalSide | A horizontal side of the browser to anchor the control against. The default is the Left side. <br> *Getter name*: **get_horizontalSide()** <br> *Setter name*: **set_horizontalSide(value)** |
| HorizontalSide |  A horizontal side of the browser to anchor the control against. The default is the Left.  |
| ScrollEffectDuration |  Length of the scrolling effectn seconds when the target control is repositioned. The default is 1.  |
| UseAnimation |  Whether or not to animate the element's transposition. The default is false.  |
| VerticalOffset |  A distance to the vertical edge of the browser in pixels from the same side of the target control. The default is 0.  |
| VerticalSide |  A vertical side of the browser to anchor the control against. The default is the Top.  |


## Methods

**EnsureValid()**

 Validates offsets. 



## Client properties

**horizontalOffset**

 A distance to the horizontal edge of the browser in pixels from the same side of the target control. The default is 0 pixels. 

_Getter name:_ get_horizontalOffset()

_Setter name:_ set_horizontalOffset(value)



**horizontalSide**

 A horizontal side of the browser to anchor the control against. The default is the Left side. 

_Getter name:_ get_horizontalSide()

_Setter name:_ set_horizontalSide(value)



**scrollEffectDuration**

 Length of the scrolling effectn seconds when the target control is repositioned. The default is 1 

_Getter name:_ get_scrollEffectDuration()

_Setter name:_ set_scrollEffectDuration(value)



**useAnimation**

 Whether or not to animate the element's transposition. (note: this value should always be true in IE6). 

_Getter name:_ get_useAnimation()

_Setter name:_ set_useAnimation(value)



**verticalOffset**

 A distance to the vertical edge of the browser in pixels from the same side of the target control. The default is 0 pixels. 

_Getter name:_ get_verticalOffset()

_Setter name:_ set_verticalOffset(value)



**verticalSide**

 A vertical side of the browser to anchor the control against. The default is the Top side. 

_Getter name:_ get_verticalSide()

_Setter name:_ set_verticalSide(value)



## Client events

**repositioned**

 Fires after control reposition 

_Add event handler method:_ add_repositioned(handler)

_Remove event handler method:_ remove_repositioned(handler)

_Raise event method:_ raise_repositioned()



**repositioning**

 Fires before control reposition 

_Add event handler method:_ add_repositioning(handler)

_Remove event handler method:_ remove_repositioning(handler)

_Raise event method:_ raise_repositioning()
