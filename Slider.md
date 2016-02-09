


# SliderExtender ([demo](http://ajaxcontroltoolkit.devexpress.com/Slider/Slider.aspx))

 The Slider extender allows upgrading an asp:TextBox to a graphical slider that allows a user to choose a numeric value from a finite range. 

 By declaring the extended TextBox as a trigger for an UpdatePanel, the Slider can fire the update whenever the handle is released. By setting RaiseChangeOnlyOnMouseUp to false, the update will be fired as soon as the Slider's value changes. The TooltipText property allows displaying some text when the mouse pointer hovers the slider's handle. A {0} placeholder in the text is replaced by the current value of the slider. 

## Properties

| Name | Description |
| --- | --- |
| BoundControlID |  ID of the TextBox or Label that dynamically displays the slider's value  |
| Decimals |  A number of decimal digits for the value  |
| EnableHandleAnimation |  Enable/disable the handle animation  |
| EnableKeyboard |  Determines if the slider responds to arrow keys when it has focus  |
| HandleCssClass |  A CSS class for the slider's handle  |
| HandleImageUrl |  The URL of an image to display as the slider's handle  |
| Length |  Width/height of a horizontal/vertical slider when the default layout is used  |
| Maximum |  Maximum value allowed  |
| Minimum |  Minimum value allowed  |
| Orientation |  Slider orientation  |
| RailCssClass |  A CSS class for the slider's rail  |
| RaiseChangeOnlyOnMouseUp |  If true, fires the change event on the extended TextBox only when the left mouse button is released  |
| Steps |  A number of discrete values inside the slider's range  |
| TooltipText |  Text to display in a tooltip when the handle is hovered _**Remarks:**_ _The {0} placeholder in the text is replaced with the current value of the slider_ |


## Client properties

**boundControlID**

 ID of the TextBox or Label that dynamically displays the slider's value 

_Getter name:_ get_boundControlID()

_Setter name:_ set_boundControlID(value)



**clientState**

 A client state 

_Getter name:_ get_clientState()

_Setter name:_ set_clientState(value)



**decimals**

 A number of decimal digits for the value 

_Getter name:_ get_decimals()

_Setter name:_ set_decimals(value)



**dragDataType**

 A slider drag data type 

_Getter name:_ get_dragDataType()



**dragMode**

 Slider drag mode 

_Getter name:_ dragMode()



**dropTargetElement**

 A slider drop target element 

_Getter name:_ get_dropTargetElement()



**enableHandleAnimation**

 Enable/disable the handle animation 

_Getter name:_ get_enableHandleAnimation()

_Setter name:_ set_enableHandleAnimation(value)



**enableKeyboard**

 Determines if the slider will respond to arrow keys when it has focus 

_Getter name:_ get_enableKeyboard()

_Setter name:_ set_enableKeyboard(value)



**handleAnimationDuration**

 Duration of the handle animation 

_Getter name:_ get_handleAnimationDuration()

_Setter name:_ set_handleAnimationDuration(value)



**handleCssClass**

 A CSS class for the slider's handle 

_Getter name:_ get_handleCssClass()

_Setter name:_ set_handleCssClass(value)



**handleImageUrl**

 The URL of an image to display as the slider's handle 

_Getter name:_ get_handleImageUrl()

_Setter name:_ set_handleImageUrl(value)



**length**

 Width/height of a horizontal/vertical slider when the default layout is used 

_Getter name:_ get_length()

_Setter name:_ set_length(value)



**maximum**

 Maximum value allowed 

_Getter name:_ get_maximum()

_Setter name:_ set_maximum(value)



**minimum**

 Minimum value allowed 

_Getter name:_ get_minimum()

_Setter name:_ set_minimum(value)



**orientation**

 Slider orientation 

_Getter name:_ get_orientation()

_Setter name:_ set_orientation(value)



**railCssClass**

 A CSS class for the slider's rail 

_Getter name:_ get_railCssClass()

_Setter name:_ set_railCssClass(value)



**raiseChangeOnlyOnMouseUp**

 If true, fires the change event on the extended TextBox only when the left mouse button is released mouse button is released 

_Getter name:_ get_raiseChangeOnlyOnMouseUp()

_Setter name:_ set_raiseChangeOnlyOnMouseUp(value)



**steps**

 A number of discrete values inside the slider's range 

_Getter name:_ get_steps()

_Setter name:_ set_steps(value)



**tooltipText**

 Text to display in a tooltip when the handle is hovered 

_Getter name:_ get_tooltipText()

_Setter name:_ set_tooltipText(value)



**value**

 A slider current value 

_Getter name:_ get_value()

_Setter name:_ set_value(value)



## Client methods

**getDragData()**

 Returns slider data 



**isSliderInitialized()**

 Determines whether the slider is initialized 



## Client events

**slideEnd**

 Fires when sliding ends 

_Add event handler method:_ add_slideEnd(handler)

_Remove event handler method:_ remove_slideEnd(handler)



**sliderInitialized**

 Fires when the slider is initialized 

_Add event handler method:_ add_sliderInitialized(handler)

_Remove event handler method:_ remove_sliderInitialized(handler)



**slideStart**

 Fires when sliding starts 

_Add event handler method:_ add_slideStart(handler)

_Remove event handler method:_ remove_slideStart(handler)



**valueChanged**

 Fires when the slider value changes 

_Add event handler method:_ add_valueChanged(handler)

_Remove event handler method:_ remove_valueChanged(handler)

