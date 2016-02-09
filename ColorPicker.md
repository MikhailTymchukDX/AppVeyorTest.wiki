


# ColorPickerExtender ([demo](http://ajaxcontroltoolkit.devexpress.com/ColorPicker/ColorPicker.aspx))

 The ColorPicker extender allows you to display a popup color picker when focus is moved to an input element. You can attach the ColorPicker extender to any ASP.NET TextBox control. 



## Properties

| Name | Description |
| --- | --- |
| EnabledOnClient |  Specifies whether or not ColorPicker behavior is available for the current element.  |
| OnClientColorSelectionChanged |  A JavaScript function that will be called when the colorSelectionChanged event is raised.  |
| OnClientHidden |  A JavaScript function that will be called when the hidden event is raised.  |
| OnClientHiding |  A JavaScript function that will be called when the hiding event is raised.  |
| OnClientShowing |  A JavaScript function that will be called when the showing event is raised.  |
| OnClientShown |  A JavaScript function that will be called when the shown event is raised.  |
| PopupButtonID |  The ID of a control to use to display the color-picker popup. _**Remarks:**_ _If this value is not set, the color picker will pop up when the TextBox control represented by TargetControlID receives focus._ |
| PopupPosition |  Indicates where the color picker popup should appear relative to the TextBox control that is being extended. _**Remarks:**_ _Values can be BottomLeft, BottomRight, TopLeft, TopRight, Left, or Right. The default is BottomLeft._ |
| SampleControlID |  The ID of a control to use to display the selected color. _**Remarks:**_ _If this value is set and the color picker popup is open, the background color of the specified control displays a color over which that the mouse pointer is hovering. If this value is not set, the selected color is not displayed._ |
| SelectedColor |  A color value that the ColorPicker extender is initialized with.  |


## Client properties

**button**

 The Sys.UI.DomElement object that represents a button to use to show the color picker. 

_Getter name:_ get_button()

_Setter name:_ set_button(value)



**enabled**

 A Boolean value that specifies whether or not ColorPicker behavior is available for the current element. 

_Getter name:_ get_enabled()

_Setter name:_ set_enabled(value)



**popupPosition**

 The Sys.Extended.UI.PositionMode object that represents where the popup should be positioned relative to the target control. The default is BottomLeft. 

_Getter name:_ get_popupPosition()

_Setter name:_ set_popupPosition(value)



**sample**

 The Sys.UI.DomElement object that represents an element to use to preview the color that is currently selected or over which a user is holding the mouse pointer. 

_Getter name:_ get_sample()

_Setter name:_ set_sample(value)



**selectedColor**

 A string that contains a color value that is represented by the text box. 

_Getter name:_ get_selectedColor()

_Setter name:_ set_selectedColor(value)



## Client methods

**hide()**

 Hides the color picker. 



**show()**

 Shows the color picker. 



## Client events

**colorSelectionChanged**

 Fires when color selection is changed. 

_Add event handler method:_ add_colorSelectionChanged(handler)

_Remove event handler method:_ remove_colorSelectionChanged(handler)

_Raise event method:_ raise_colorSelectionChanged()



**hidden**

 Fires after the control is hidden. 

_Add event handler method:_ add_hidden(handler)

_Remove event handler method:_ remove_hidden(handler)

_Raise event method:_ raise_hidden()



**hiding**

 Fires when the control is being hidden. 

_Add event handler method:_ add_hiding(handler)

_Remove event handler method:_ remove_hiding(handler)

_Raise event method:_ raise_hiding()



**showing**

 Fires when the control is being shown. 

_Add event handler method:_ add_showing(handler)

_Remove event handler method:_ remove_showing(handler)

_Raise event method:_ raise_showing()



**shown**

 Fires after the control is shown. 

_Add event handler method:_ add_shown(handler)

_Remove event handler method:_ remove_shown(handler)

_Raise event method:_ raise_shown()
