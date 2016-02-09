


# BalloonPopupExtender ([demo](http://ajaxcontroltoolkit.devexpress.com/BalloonPopup/BalloonPopup.aspx))

 The BalloonPopupExtender control displays a popup which can contain any content. 



## Properties

| Name | Description |
| --- | --- |
| BalloonPopupControlID |  The ID of the control to display  |
| BalloonSize |  Optional setting specifying the size of balloon popup. (Small, Medium and Large). Default value is Small  |
| BalloonStyle |  Optional setting specifying the theme of balloon popup. Default value is Rectangle  |
| CustomClassName |  This is required if user choose BalloonStyle to Custom. This specifies the name of the css class for the custom theme  |
| CustomCssUrl |  This is required if user choose BalloonStyle to Custom. This specifies the url of custom css which will display custom theme  |
| DisplayOnClick |  Optional setting specifying whether to display balloon popup on the client onClick event. Default value is true  |
| DisplayOnFocus |  Optional setting specifying whether to display balloon popup on the client onFocus event. Default value is false  |
| DisplayOnMouseOver |  Optional setting specifying whether to display balloon popup on the client onMouseOver event. Default value is false  |
| ExtenderControlID |  Extender control ID  |
| OffsetX |  Optional X (horizontal) offset for the popup window (relative to the target control). Default value is 0  |
| OffsetY |  Optional Y (vertical) offset for the popup window (relative to the target control). Default value is 0  |
| OnHide |  The OnHide animation will be played each time the popup is hidden  |
| OnShow |  The OnShow animation will be played each time the popup is displayed. The popup will be positioned correctly but hidden _**Remarks:**_ _The animation can use to display the popup along with any other visual effects_ |
| Position |  Optional setting specifying where the popup should be positioned relative to the target control _**Remarks:**_ _(TopRight, TopLeft, BottomRight, BottomLeft, Auto) Default value is Auto_ |
| ScrollBars |  Optional setting specifying whether to display scrollbar if contents are overflowing. Default value is Auto  |
| UseShadow |  Optional setting specifying whether to display shadow of balloon popup or not  |


## Client properties

**balloonPopopControlID**

 The ID of the control to display 

_Getter name:_ get_balloonPopupControlID()

_Setter name:_ set_balloonPopupControlID(value)



**balloonPopupPosition**

 Optional setting specifying where the popup should be positioned relative to the target control. Default value is Auto 

_Getter name:_ get_balloonPopupPosition()

_Setter name:_ set_balloonPopupPosition(value)



**balloonPopupStyle**

 Optional setting specifying the theme of balloon popup. Default value is Rectangle 

_Getter name:_ get_balloonPopupStyle()

_Setter name:_ set_balloonPopupStyle(value)



**balloonSize**

 Optional setting specifying the size of balloon popup. Default value is Small 

_Getter name:_ get_balloonSize()

_Setter name:_ set_balloonSize(value)



**customClassName**

 This is required if user choose BalloonStyle to Custom. This specifies the name of the css class for the custom theme 

_Getter name:_ get_customClassName()

_Setter name:_ set_customClassName(value)



**displayOnClick**

 Optional setting specifying whether to display balloon popup on the client onClick event. Default value is true 

_Getter name:_ get_displayOnClick()

_Setter name:_ set_displayOnClick(value)



**displayOnFocus**

 Optional setting specifying whether to display balloon popup on the client onFocus event. Default value is false 

_Getter name:_ get_displayOnFocus()

_Setter name:_ set_displayOnFocus(value)



**displayOnMouseOver**

 Optional setting specifying whether to display balloon popup on the client onMouseOver event. Default value is false 

_Getter name:_ get_displayOnMouseOver()

_Setter name:_ set_displayOnMouseOver(value)



**extenderControlID**

 Extender control ID 

_Getter name:_ get_extenderControlID()

_Setter name:_ set_extenderControlID(value)



**offsetX**

 Optional X (horizontal) offset for the popup window (relative to the target control) 

_Getter name:_ get_offsetX()

_Setter name:_ set_offsetX(value)



**offsetY**

 Optional Y (horizontal) offset for the popup window (relative to the target control) 

_Getter name:_ get_offsetY()

_Setter name:_ set_offsetY(value)



**onHide**

 Generic OnHide Animation's JSON definition 

_Getter name:_ get_onHide()

_Setter name:_ set_onHide(value)



**onShow**

 Generic OnShow Animation's JSON definition 

_Getter name:_ get_onShow()

_Setter name:_ set_onShow(value)



**onShowBehavior**

 Generic OnShow Animation's behavior 

_Getter name:_ get_onShowBehavior()



**popupVisible**

 Whether popup is visible. Default value is false 

_Getter name:_ get_popupVisible()



**scrollBars**

 Optional setting specifying whether to display scrollbar if contents are overflowing. Default value is Auto 

_Getter name:_ get_scrollBars()

_Setter name:_ set_scrollBars(value)



**useShadow**

 Optional setting specifying whether to display shadow of balloon popup or not. Default value is true 

_Getter name:_ get_useShadow()

_Setter name:_ set_useShadow(value)



## Client methods

**hidePopup()**

 Hides the popup 



**onHide()**

 Play the OnHide animation 



**onHideBehavior()**

 Generic OnHide Animation's behavior 



**onShow()**

 Play the OnShow animation 



**pageHeight()**

 Calculates container height 



**pageWidth()**

 Calculates container width 



**posLeft()**

 Calculates popup left offset 



**posTop()**

 Calculates popup top offset 



**showPopup()**

 Shows the popup 



## Client events

**hidden**

 Fires when popup is hidden 

_Add event handler method:_ add_hidden(handler)

_Remove event handler method:_ remove_hidden(handler)

_Raise event method:_ raise_hidden()



**hiding**

 Fires when popup is hiding 

_Add event handler method:_ add_hiding(handler)

_Remove event handler method:_ remove_hiding(handler)

_Raise event method:_ raise_hiding()



**showing**

 Fires when popup is showing 

_Add event handler method:_ add_showing(handler)

_Remove event handler method:_ remove_showing(handler)

_Raise event method:_ raise_showing()



**shown**

 Fires when popup is shown 

_Add event handler method:_ add_shown(handler)

_Remove event handler method:_ remove_shown(handler)

_Raise event method:_ raise_shown()
