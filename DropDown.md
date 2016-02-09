


# DropDownExtender ([demo](http://ajaxcontroltoolkit.devexpress.com/DropDown/DropDown.aspx))

 DropDown is an ASP.NET AJAX extender that can be attached almost to any ASP.NET control to provide a SharePoint-style drop-down menu. 



## Properties

| Name | Description |
| --- | --- |
| DropArrowBackColor |  An arrow's background color.  |
| DropArrowImageUrl |  An arrow's image URL.  |
| DropArrowWidth |  Arrow width.  |
| DropDownControlID |  A ID of a control that will be displayed as a dropdown.  |
| HighlightBackColor |  Highlight background color.  |
| HighlightBorderColor |  Highlight border color.  |
| OnClientPopulated |  The populated event  |
| OnClientPopulating |  The populating event  |
| OnClientPopup |  The popup event  |
| OnHide |  OnHide animation will be played each time the dropdown is hidden.  |
| OnShow |  OnShow animation will be played each time the dropdown is displayed. The dropdown will be positioned correctly but hidden. Animation can be used to display the dropdown with other visual effects.  |


## Client properties

**dropArrowBackgroundColor**

 The arrow's background color of the DropDown control. 

_Getter name:_ get_dropArrowBackgroundColor()

_Setter name:_ set_dropArrowBackgroundColor(value)



**dropArrowImageUrl**

 The arrow image URL of the DropDown control. 

_Getter name:_ get_dropArrowImageUrl()

_Setter name:_ set_dropArrowImageUrl(value)



**dropArrowWidth**

 The arrow width of the DropDown control. 

_Getter name:_ get_dropArrowWidth()

_Setter name:_ set_dropArrowWidth(value)



**dropDownControl**

 A drop-down control. 

_Getter name:_ get_dropDownControl()

_Setter name:_ set_dropDownControl(value)



**highlightBackgroundColor**

 The highlighted background color of the DropDown control. 

_Getter name:_ get_highlightBackgroundColor()

_Setter name:_ set_highlightBackgroundColor(value)



**highlightBorderColor**

 TThe highlighted border color of the DropDown control. 

_Getter name:_ get_highlightBorderColor()

_Setter name:_ set_highlightBorderColor(value)



**isOpen**

 A Boolean value that specifies whether the DropDown control is open. 

_Getter name:_ get_isOpen()



**isOver**

 A Boolean value that specifies whether or not the cursor is over the DropDown control. 

_Getter name:_ get_isOver()



**onHide**

 A JSON definition of a generic OnHide animation. 

_Getter name:_ get_onHide()

_Setter name:_ set_onHide(value)



**onHideBehavior**

 The Sys.Extended.UI.Animation.GenericAnimationBehavior object containing the generic OnHide animation behavior. 

_Getter name:_ get_onHideBehavior()



**onShow**

 A JSON definition of a generic OnShow animation. 

_Getter name:_ get_onShow()

_Setter name:_ set_onShow(value)



**onShowBehavior**

 The Sys.Extended.UI.Animation.GenericAnimationBehavior object containing the generic OnShow animation behavior. 

_Getter name:_ get_onShowBehaior()



## Client methods

**hide()**

 Hides a drop-down list. 



**onHide()**

 Play OnHide animation. 



**onShow()**

 Plays OnShow animation. 



**show()**

 Shows a drop-down list. 



## Client events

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



**hoverOut**

 Fires on hovering out of the control. 

_Add event handler method:_ add_hoverOut(handler)

_Remove event handler method:_ remove_hoverOut(handler)

_Raise event method:_ raise_hoverOut()



**hoverOver**

 Fires on hovering over the control. 

_Add event handler method:_ add_hoverOver(handler)

_Remove event handler method:_ remove_hoverOver(handler)

_Raise event method:_ raise_hoverOver()



**popup**

 Fires when the popup is shown. 

_Add event handler method:_ add_popup(handler)

_Remove event handler method:_ remove_popup(handler)

_Raise event method:_ raise_popup()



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
