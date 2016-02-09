


# PopupControlExtender ([demo](http://ajaxcontroltoolkit.devexpress.com/PopupControl/PopupControl.aspx))

 PopupControl is an ASP.NET AJAX extender that can be attached to any control to open a popup window that displays additional content. This popup window will probably be interactive and located within an ASP.NET AJAX UpdatePanel. So, it will perform complex server-based processing (including postbacks) without affecting the rest of the page. The popup window can contain any content including ASP.NET server controls, HTML elements, etc. Once work of the popup window is done, a simple server-side call dismisses it and triggers any relevant script on the client to run and update the page dynamically. 



## Properties

| Name | Description |
| --- | --- |
| CommitProperty |  Optional setting specifying a property of the control being extended that should be set with the result of the popup _**Remarks:**_ _If the property value is missing (an empty line), the default "value" property will be used_ |
| CommitScript |  Optional setting specifying an additional script to run after the result of the popup is set  |
| ExtenderControlID |  The ID of the extender control  |
| OffsetX |  The number of pixels to offset the Popup from its default position, as specified by Position  |
| OffsetY |  The number of pixels to offset the Popup from its default position, as specified by Position  |
| OnHide |  OnHide animation will be played each time the popup is hidden  |
| OnShow |  OnShow animation will be played each time the popup is displayed. The popup will be positioned correctly but hidden. Animation can be used to display the popup with other visual effects  |
| PopupControlID |  The ID of the control to display  |
| Position |  Optional setting specifying where the popup should be positioned relative to the target control (Left, Right, Top, Bottom, or Center)  |


## Methods

**Cancel()**

 Cancels the popup control and hides it abandoning results 



**Commit(result)**

 Commits the popup control and hides it applying the specified result 

_Params:_

* **result**
    * _Type:_ String
    * _Description:_ Result


**GetProxyForCurrentPopup(page)**

 Returns a proxy PopupControlExtender representing the currently active popup on the specified page 

 Only the Cancel and Commit methods should be called on the proxy _Params:_

* **page**
    * _Type:_ Page
    * _Description:_ Page


## Client properties

**commitProperty**

 The property of a control being extended that should be set with the result of the popup 

_Getter name:_ get_commitProperty()

_Setter name:_ set_commitProperty(value)



**commitScript**

 An additional script to run after the result of the popup is set 

_Getter name:_ get_commitScript()

_Setter name:_ set_commitScript(value)



**extenderControlID**

 The ID of the extender control 

_Getter name:_ get_extenderControlID()

_Setter name:_ set_extenderControlID(value)



**offsetX**

 The number of pixels to horizontally offset the Popup from its default position 

_Getter name:_ get_offsetX()

_Setter name:_ set_offsetX(value)



**offsetY**

 The number of pixels to vertically offset the Popup from its default position 

_Getter name:_ get_offsetY()

_Setter name:_ set_offsetY(value)



**onHide**

 A JSON definition of generic OnHide Animation 

_Getter name:_ get_onHide()

_Setter name:_ set_onHide(value)



**onHideBehavior**

 Generic OnHide Animation behavior 

_Getter name:_ get_onHideBehavior()



**onShow**

 A JSON definition of generic OnShow Animation 

_Getter name:_ get_onShow()

_Setter name:_ set_onShow(value)



**onShowBehavior**

 Generic OnShow Animation behavior 

_Getter name:_ get_onShowBehavior()



**popupControlID**

 The ID of the control to display 

_Getter name:_ get_popupControlID()

_Setter name:_ set_popupControlID(value)



**popupVisible**

 Determines whether or not the popup is visible 

_Getter name:_ get_popupVisible()



**position**

 Determines where the popup should be positioned relative to the target control (Left, Right, Top, Bottom, or Center) 

_Getter name:_ get_position()

_Setter name:_ set_position(value)



## Client methods

**hidePopup()**

 Hides the popup 



**onHide()**

 Plays OnHide animation 



**onShow()**

 Plays OnShow animation 



**showPopup()**

 Shows the popup 



## Client events

**hidden**

 Firs after the popup is hidden 

_Add event handler method:_ add_hidden(handler)

_Remove event handler method:_ remove_hidden(handler)

_Raise event method:_ raise_hidden()



**hiding**

 Fires when the popup is being hidden 

_Add event handler method:_ add_hiding(handler)

_Remove event handler method:_ remove_hiding(handler)

_Raise event method:_ raise_hiding()



**showing**

 Fires when the popup is being shown 

_Add event handler method:_ add_showing(handler)

_Remove event handler method:_ remove_showing(handler)

_Raise event method:_ raise_showing()



**shown**

 Fires after the popup is shown 

_Add event handler method:_ add_shown(handler)

_Remove event handler method:_ remove_shown(handler)

_Raise event method:_ raise_shown()
