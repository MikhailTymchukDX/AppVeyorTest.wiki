


# HoverMenuExtender ([demo](http://ajaxcontroltoolkit.devexpress.com/HoverMenu/HoverMenu.aspx))

 HoverMenu is an ASP.NET AJAX Control Toolkit extender that can be attached to any ASP.NET WebControl and associates that control with a popup panel to display additional content. 



## Properties

| Name | Description |
| --- | --- |
| HoverCssClass |  A CSS class to apply to the target when the hover menu popup is visible  |
| HoverDelay |  Time in milliseconds before the popup is displayed after hovering over the target control. _**Remarks:**_ _Default is 0._ |
| OffsetY |  The number of pixels to offset the popup from its default position as specified by PopupPosition. Default is 0  |
| OnHide |  OnHide animation will be played each time the hover menu is hidden.  |
| OnShow |  OnShow animation will be played each time the hover menu is displayed. _**Remarks:**_ _The hover menu will be positioned correctly but hidden. Animation can be used to display the hover menu with other visual effects._ |
| PopDelay |  Time in milliseconds for the popup to remain visible after the mouse moves away from the target control. _**Remarks:**_ _Default is 0._ |
| PopupControlID |  A control's ID to display when the mouse is over the target control.  |
| PopupPosition |  The popup element position when it is shown. _**Remarks:**_ _This can be any value from the HoverMenuPopupPosition enumeration, and the position can be modified by setting the OffsetX and/or OffsetY properties. Can be Left, Right, Top, Bottom, Center. Center is default._ |


## Client properties

**hoverCssClass**

 A CSS class used on hovering. 

_Getter name:_ get_hoverCssClass()

_Setter name:_ set_hoverCssClass(value)



**hoverDelay**

 A number representing a time delay after the mouse enters the target and before the popup is shown (in milliseconds). 

_Getter name:_ get_hoverDelay()

_Setter name:_ set_hoverDelay(value)



**offsetX**

 The number of pixels to offset the popup from its default horizontal position. 

_Getter name:_ get_offsetX()

_Setter name:_ set_offsetX(value)



**offsetY**

 The number of pixels to offset the popup from its default vertical position. 

_Getter name:_ get_offsetY()

_Setter name:_ set_offsetY(value)



**onHide**

 A JSON definition of a genericOnHide animation. 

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

_Getter name:_ get_onShowBehavior()



**popDelay**

 A number representing a time delay from the moment the mouse enters the target to the time when the popup is shown (displayed in milliseconds). 

_Getter name:_ get_popDelay()

_Setter name:_ set_popDelay(value)



**popupElement**

 Sys.UI.DomElement that acts as a popup and is displayed on hovering. 

_Getter name:_ get_popupElement()

_Setter name:_ set_popupElement(value)



**popupPosition**

 The Sys.Extended.UI.HoverMenuPopupPosition object that contains the location where the popup should be positioned relative to the target control. 

_Getter name:_ get_popupPosition()

_Setter name:_ set_popupPosition(value)



## Client methods

**onHide()**

 Plays OnHide animation. 



**onShow()**

 Plays OnHide animation. 



## Client events

**hidden**

 Fires after the hover menu is hidden. 

_Add event handler method:_ add_hidden(handler)

_Remove event handler method:_ remove_hidden(handler)

_Raise event method:_ raise_hidden()



**hiding**

 Fires when the hover menu is being hidden. 

_Add event handler method:_ add_hiding(handler)

_Remove event handler method:_ remove_hiding(handler)

_Raise event method:_ raise_hiding()



**showing**

 Fires when the hover menu is being shown. 

_Add event handler method:_ add_showing(handler)

_Remove event handler method:_ remove_showing(handler)

_Raise event method:_ raise_showing()



**shown**

 Fires after the hover menu is shown. 

_Add event handler method:_ add_shown(handler)

_Remove event handler method:_ remove_shown(handler)

_Raise event method:_ raise_shown()
