


# MultiHandleSliderExtender ([demo](http://ajaxcontroltoolkit.devexpress.com/MultiHandleSlider/MultiHandleSlider.aspx))

 The MultiHandleSlider extender provides a feature-rich extension to a regular asp:Textbox control. It allows you to choose a single value or multiple values in a range through a graphical slider interface. It supports one handle, dual handles, or any number of handles bound to values of the asp:TextBox or asp:Label controls. It also provides options for read-only access, custom graphic styling, hover and drag handle styles, as well as the mouse and keyboard support for accessibility. 



## Properties

| Name | Description |
| --- | --- |
| BoundControlID |  ID of a control to use for a single handle _**Remarks:**_ _Only used as a backward-compatibility feature for users that wish to upgrade their existing controls. The server control should be a TextBox or Label control_ |
| CssClass |  A master style to apply to slider graphical elements  |
| Decimals |  The number of decimal digits in a single slider's value _**Remarks:**_ _0 means an integer value. Only used as a backward-compatibility feature for users wishing to upgrade their existing controls_ |
| EnableHandleAnimation |  Determines if the slider handles display of an animation effect when the position is changed  |
| EnableInnerRangeDrag |  Determines if the inner rail range can be dragged as a whole, moving both handles defining it  |
| EnableKeyboard |  Determines if the slider will respond to arrow keys when it has focus  |
| EnableMouseWheel |  Determines if the slider will respond to the mouse wheel when it has focus  |
| EnableRailClick |  Determines if clicking the rail will detect and move the closest handle  |
| HandleAnimationDuration |  Determines the total duration of an animation effect in seconds  |
| HandleCssClass |  A CSS class of a single handle _**Remarks:**_ _Only used as a backward-compatibility feature for users wishing to upgrade their existing controls_ |
| HandleImageUrl |  URL for an image to display in the slider's handle _**Remarks:**_ _Only used as a backward-compatibility feature for users wishing to upgrade their existing controls_ |
| Increment |  Determines the number of slider points to increment or decrement using the keyboard or mouse wheel. It is ignored if the steps property is used  |
| InnerRailStyle |  Determines how the inner rail style is handled  |
| IsReadOnly |  Determines if the slider and its values can be manipulated  |
| IsServerControl |  Determines if a control is server-side  |
| Length |  The slider rail length in pixels  |
| Maximum |  The highest value on the slider  |
| Minimum |  The lowest value on the slider  |
| MultiHandleSliderTargets |  The list of controls used to bind slider handle values. These should be Label or TextBox controls  |
| OnClientDrag |  An event raised when a user drags the slider  |
| OnClientDragEnd |  An event raised when a user drops the slider  |
| OnClientDragStart |  An event raised when a user initiates the drag operation on the slider  |
| OnClientLoad |  An event raised when the slider is completely loaded on the page  |
| OnClientValueChanged |  An event raised when the slider changes its state  |
| Orientation |  Determines if the slider's orientation is horizontal or vertical  |
| RailCssClass |  A CSS class for the slider's rail element _**Remarks:**_ _Only used as a backward-compatibility feature for users wishing to upgrade their existing controls_ |
| RaiseChangeOnlyOnMouseUp |  Determines if changes events to the slider's values are raised during dragging. Otherwise, they are raised when dragging is completed  |
| ShowHandleDragStyle |  Determines if the slider handles will show a style effect when they are being dragged  |
| ShowHandleHoverStyle |  Determines if the slider handles will show a style effect when they are hovered over  |
| ShowInnerRail |  Determines if the slider will show an inner selected range rail. Otherwise, it will be displayed as a uniform rail  |
| Steps |  Determines the number of discrete locations on the slider. Otherwise, the slider is continous  |
| TooltipText |  Determines text to display as a tooltip; {0} denotes the current handle's value in the format string  |


## Client properties

**boundControlID**

 ID of a control to use for a single handle 

_Getter name:_ get_boundControlID()

_Setter name:_ set_boundControlID(value)



**cssClass**

 A master style to apply to slider graphical elements 

_Getter name:_ get_cssClass()

_Setter name:_ set_cssClass(value)



**decimals**

 The number of decimal digits in a single slider's value 

_Getter name:_ get_decimals()

_Setter name:_ set_decimals(value)



**enableHandleAnimation**

 Determines if the slider handles display an animation effect when the position is changed 

_Getter name:_ get_enableHandleAnimation()

_Setter name:_ set_enableHandleAnimation(value)



**enableInnerRangeDrag**

 Determines if the inner rail range can be dragged as a whole moving both handles defining it 

_Getter name:_ get_enableInnerRangeDrag()

_Setter name:_ set_enableInnerRangeDrag(value)



**enableKeyboard**

 Determines if the slider will respond to arrow keys when it has focus 

_Getter name:_ get_enableKeyboard()

_Setter name:_ set_enableKeyboard(value)



**enableMouseWheel**

 Determines if the slider will respond to the mouse wheel when it has focus 

_Getter name:_ get_enableMouseWheel()

_Setter name:_ set_enableMouseWheel(value)



**enableRailClick**

 Determines if clicking the rail will detect and move the closest handle 

_Getter name:_ get_enableRailClick()

_Setter name:_ set_enableRailClick(value)



**handleAnimationDuration**

 Determines the total duration of the animation effect in seconds 

_Getter name:_ get_handleAnimationDuration()

_Setter name:_ set_handleAnimationDuration(value)



**handleCssClass**

 A CSS class of a single handle 

_Getter name:_ get_handleCssClass()

_Setter name:_ set_handleCssClass(value)



**handleImageUrl**

 URL for an image to display in the slider's handle 

_Getter name:_ get_handleImageUrl()

_Setter name:_ set_handleImageUrl(value)



**increment**

 Determines the number of slider points to increment or decrement using the keyboard or mouse wheel. It is ignored if the steps property is used 

_Getter name:_ get_increment()

_Setter name:_ set_increment(value)



**innerRailStyle**

 Determines how the inner rail style is handled 

_Getter name:_ get_innerRailStyle()

_Setter name:_ set_innerRailStyle(value)



**isReadOnly**

 Determines if the slider and its values can be manipulated 

_Getter name:_ get_isReadOnly()

_Setter name:_ set_isReadOnly(value)



**length**

 The slider rail length in pixels 

_Getter name:_ get_length()

_Setter name:_ set_length(value)



**maximum**

 The highest value on the slider 

_Getter name:_ get_maximum()

_Setter name:_ set_maximum(value)



**minimum**

 The lowest value on the slider 

_Getter name:_ get_minimum()

_Setter name:_ set_minimum(value)



**multiHandleSliderTargets**

 The list of controls used to bind slider handle values. These should be Label or TextBox controls 

_Getter name:_ get_multiHandleSliderTargets()

_Setter name:_ set_multiHandleSliderTargets(value)



**orientation**

 Determines if the slider's orientation is horizontal or vertical 

_Getter name:_ get_orientation()

_Setter name:_ set_orientation(value)



**railCssClass**

 A CSS class for the slider's rail element 

_Getter name:_ get_railCssClass()

_Setter name:_ set_railCssClass(value)



**raiseChangeOnlyOnMouseUp**

 Determines if changes events to the slider's values are raised during dragging. Otherwise, they are raised when dragging is completed 

_Getter name:_ get_raiseChangeOnlyOnMouseUp()

_Setter name:_ set_raiseChangeOnlyOnMouseUp(value)



**showHandleDragStyle**

 Determines if the slider handles will show a style effect when they are being dragged 

_Getter name:_ get_showHandleDragStyle()

_Setter name:_ set_showHandleDragStyle(value)



**showHandleHoverStyle**

 Determines if the slider handles will show a style effect when they are hovered over 

_Getter name:_ get_showHandleHoverStyle()

_Setter name:_ set_showHandleHoverStyle(value)



**showInnerRail**

 Determines if the slider will show an inner selected range rail. Otherwise, it will be displayed as a uniform rail 

_Getter name:_ get_showInnerRail()

_Setter name:_ set_showInnerRail(value)



**sliderInitialized**

 Determines whether or not this slider is initialized 

_Getter name:_ get_sliderInitialized()



**steps**

 Determines the number of discrete locations on the slider. Otherwise, the slider is continous 

_Getter name:_ get_steps()

_Setter name:_ set_steps(value)



**tooltipText**

 Determines the text to display as a tooltip; {0} denotes the current handle's value in the format string 

_Getter name:_ get_tooltipText()

_Setter name:_ set_tooltipText(value)



**value**

 A value of a single bound control for backward compatibility of the existing slider and tests. Can be used only in this context 

_Getter name:_ get_value()

_Setter name:_ set_value(value)



**values**

 A list of all handle values as a comma-delimited string 

_Getter name:_ get_values()



## Client methods

**getValue(index)**

 Returns a value of a specific slider handle programmatically by index 

_Params:_

* **index**
    * _Type:_ Number
    * _Description:_ Handle index


**onDrag()**

 Raises the OnDrag event 



**onDragEnd()**

 Raises the OnDragEnd event 



**onDragStart()**

 Raises the OnDragStart event 



**setValue(index, value)**

 Sets a value of a specific slider handle programmatically by index 

_Params:_

* **index**
    * _Type:_ Number
    * _Description:_ Handle index


* **value**
    * _Type:_ Number
    * _Description:_ Value


## Client events

**drag**

 The event is raised when the user drags the slider 

_Add event handler method:_ add_drag(handler)

_Remove event handler method:_ remove_drag(handler)



**dragEnd**

 The event is raised when the user drops the slider 

_Add event handler method:_ add_dragEnd(handler)

_Remove event handler method:_ remove_dragEnd(handler)



**dragStart**

 The event is raised when a user initiates the drag operation on the slider 

_Add event handler method:_ add_dragStart(handler)

_Remove event handler method:_ remove_dragStart(handler)



**load**

 The event is raised when the slider is completely loaded on the page 

_Add event handler method:_ add_load(handler)

_Remove event handler method:_ remove_load(handler)



**valueChanged**

 The event is raised when the slider changes its state 

_Add event handler method:_ add_valueChanged(handler)

_Remove event handler method:_ remove_valueChanged(handler)
