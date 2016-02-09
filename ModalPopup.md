


# ModalPopupExtender ([demo](http://ajaxcontroltoolkit.devexpress.com/ModalPopup/ModalPopup.aspx))

 The ModalPopup extender allows you to display content in an element that mimics a modal dialog box, which prevents a user from interacting with the rest of pages. The modal content can contain any hierarchy of controls. It is displayed above background (in z-order) that can have a custom style applied to it. Clicking OK or Cancel in the modal popup dismisses the content and optionally runs a custom script. The custom script is typically used to apply changes that were made in the modal popup. If a postback is required, you can allow the OK or Cancel control to perform a postback. By default, the modal content is centered on the page. However, you can set absolute positiniong and set only X or Y to center the content vertically or horizontally. 



## Properties

| Name | Description |
| --- | --- |
| BackgroundCssClass |  A CSS class to apply to the background when the modal popup is displayed  |
| CancelControlID |  ID of an element that cancels the modal popup  |
| Drag |  A Boolean value that specifies whether or not the modal popup can be dragged _**Remarks:**_ _This property is obsolete_ |
| DropShadow |  Set to True to automatically add a drop shadow to the modal popup  |
| OkControlID |  ID of an element that dismisses the modal popup  |
| OnCancelScript |  A script to run when the modal popup is dismissed using the element specified in CancelControlID  |
| OnHidden |  Animation to perform once the modal popup is hidden  |
| OnHiding |  Animation to perform just before the modal popup is hidden. The popup closes only after animation completes  |
| OnOkScript |  A script to run when the modal popup is dismissed using the element specified in OkControlID  |
| OnShowing |  Animation to perform just before the modal popup is shown  |
| OnShown |  Animation to perform once the modal popup is shown  |
| PopupControlID |  ID of an element to display as a modal popup  |
| PopupDragHandleControlID |  ID of the embedded element that contains a popup header and title that will be used as a drag handle  |
| RepositionMode |  A value that determines if the popup must be repositioned when the window is resized or scrolled  |
| X |  The X coordinate of the top/left corner of the modal popup _**Remarks:**_ _If this value is not specified, the popup will be centered horizontally_ |
| Y |  The Y coordinate of the top/left corner of the modal popup _**Remarks:**_ _If this value is not specified, the popup will be centered vertically_ |


## Client properties

**backgroundCssClass**

 A CSS class to apply to the background when the modal popup is displayed 

_Getter name:_ get_backgroundCssClass()

_Setter name:_ set_backgroundCssClass(value)



**cancelControlID**

 ID of an element that cancels the modal popup 

_Getter name:_ get_cancelControlID()

_Setter name:_ set_cancelControlID(value)



**drag**

 A Boolean value that specifies whether or not the modal popup can be dragged 

_Getter name:_ get_drag()

_Setter name:_ set_drag(value)



**dropShadow**

 A Boolean value that specifies whether or not a drop shadow should be added to the modal popup 

_Getter name:_ get_dropShadow()

_Setter name:_ set_dropShadow(value)



**okControlID**

 ID of an element that dismisses the modal popup 

_Getter name:_ get_okControlID()

_Setter name:_ set_okControlID(value)



**onCancelScript**

 A script to run when the modal popup is dismissed by the element specified using the cancelControlID property 

_Getter name:_ get_onCancelScript()

_Setter name:_ set_onCancelScript(value)



**onHidden**

 A JSON definition of generic OnShowing Animation. Played before the Popup is hidden 

_Getter name:_ get_onHidden()

_Setter name:_ set_onHidden(value)



**onHiding**

 A JSON definition of generic OnShowing Animation. Played before the Popup is being hidden 

_Getter name:_ get_onHiding()

_Setter name:_ set_onHiding(value)



**onOkScript**

 A script to run when the modal popup is dismissed by the element specified using the okControlID property 

_Getter name:_ get_onOkScript()

_Setter name:_ set_onOkScript(value)



**onShowing**

 A JSON definition of generic OnShowing Animation. Played before the Popup is being shown 

_Getter name:_ get_onShowing()

_Setter name:_ set_onShowing(value)



**onShown**

 A JSON definition of generic OnShowing Animation. Played before the Popup is shown 

_Getter name:_ get_onShown()

_Setter name:_ set_onShown(value)



**popupControlID**

 ID of an element to display as a modal popup 

_Getter name:_ get_popupControlID()

_Setter name:_ set_popupControlID(value)



**popupDragHandleControlID**

 ID of an element to display as a drag handle for the modal popup 

_Getter name:_ get_popupDragHandleControlID()

_Setter name:_ set_popupDragHandleControlID(value)



**repositionMode**

 The Sys.Extended.UI.ModalPopupRepositionMode object that determines whether the modal popup should be repositioned on window resize or scroll 

_Getter name:_ get_repositionMode()

_Setter name:_ set_repositionMode(value)



**x**

 The distance from the left side of the modal popup to the left border of the browser window in pixels 

_Getter name:_ get_x()

_Setter name:_ set_x(value)



**y**

 The distance from the top side of the modal popup to the top border of the browser window in pixels 

_Getter name:_ get_y()

_Setter name:_ set_y(value)



## Client methods

**disableTab()**

 Changes tab indices so that tabbing moves focus only through the modal dialog box 



**hide()**

 Hides an element that is referenced by the PopupControlID property 



**restoreTab()**

 Restores tab indices from the page 



**show()**

 Displays an element that is referenced by the PopupControlID property as a modal dialog box 



## Client events

**hidden**

 Fires when the popup is hidden 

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

 Fires when the popup is shown 

_Add event handler method:_ add_shown(handler)

_Remove event handler method:_ remove_shown(handler)

_Raise event method:_ raise_shown()
