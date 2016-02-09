


# TabPanel ([demo](http://ajaxcontroltoolkit.devexpress.com/Tabs/Tabs.aspx))

 TabPanel is a part of the TabContainer element. It can be used to organize page content. Each TabPanel defines its HeaderText or HeaderTemplate as well as the ContentTemplate that defines its content.The most recent tab should remain selected after a postback, and the Enabled state of tabs should be preserved after a postback. 



## Properties

| Name | Description |
| --- | --- |
| ContentTemplate |  TemplateInstance.Single ITemplate to use for rendering the body  |
| DynamicContextKey |  An arbitrary string value to be passed to the dynamically populated Web method  |
| DynamicServiceMethod |  The name of a method to call on the page or web service  |
| DynamicServicePath |  The URL of the web service to call  |
| Enabled |  Determines whether or not to display a tab for the TabPanel by default _**Remarks:**_ _This can be changed on the client side_ |
| HeaderTemplate |  TemplateInstance.Single ITemplate to use to render the header  |
| HeaderText |  Text to display in the tab  |
| OnClientClick |  The name of a JavaScript function to attach to the tab's client-side Click event  |
| OnClientPopulated |  A handler to attach to the client-side populated event  |
| OnClientPopulating |  A handler to attach to the client-side populating event  |
| OnDemandMode |  Determines whether or not to load a tab (Always, Once, None) when the container's onDemand property is true  |
| ScrollBars |  Detemines whether or not to display scrollbars (None, Horizontal, Vertical, Both, Auto) in the body of the TabPanel  |
| UpdatePanelID |  Introduces UpdatePanelID to the client side by prototyping it  |
| WasLoadedOnce |  Determines the loading status of the tab in Once demand mode  |


## Client properties

**dynamicContextKey**

 An arbitrary string value to be passed to the dynamically populated web method 

_Getter name:_ get_dynamicContextKey()

_Setter name:_ set_dynamicContextKey(value)



**dynamicServiceMethod**

 The name of the method to call on the page or web service 

_Getter name:_ get_dynamicServiceMethod()

_Setter name:_ set_dynamicServiceMethod(value)



**dynamicServicePath**

 The URL of the web service to call 

_Getter name:_ get_dynamicServicePath()

_Setter name:_ set_dynamicServicePath(value)



**enabled**

 Determines whether or not to display the tab for the TabPanel by default 

_Getter name:_ get_enabled()

_Setter name:_ set_enabled(value)



**headerTab**

 A header tab 

_Getter name:_ get_headerTab()

_Setter name:_ set_headerTab(value)



**headerText**

 Text to display in the tab 

_Getter name:_ get_headerText()

_Setter name:_ set_headerText(value)



**onDemandMode**

 Determines whether or not to load the tab (Always, Once, None) when the container's onDemand property is true 

_Getter name:_ get_onDemandMode()

_Setter name:_ set_onDemandMode(value)



**owner**

 The owner TabContainer 

_Getter name:_ get_owner()

_Setter name:_ set_owner(value)



**ownerID**

 The ID of the owner TabContainer element 

_Getter name:_ get_ownerID()

_Setter name:_ set_ownerID(value)



**scrollBars**

 Determines whether or not to display scrollbars (None, Horizontal, Vertical, Both, Auto) in the body of the TabPanel 

_Getter name:_ get_scrollBars()

_Setter name:_ set_scrollBars(value)



**tabIndex**

 The current tab index 

_Getter name:_ get_tabIndex()



**updatePanelID**

 ID of the panel to update 

_Getter name:_ get_updatePanelID()

_Setter name:_ set_updatePanelID(value)



**wasLoadedOnce**

 Determines the loading status of the tab in Once demand mode 

_Getter name:_ get_wasLoadedOnce()

_Setter name:_ set_wasLoadedOnce(value)



## Client events

**click**

 Fires on a click 

_Add event handler method:_ add_click(handler)

_Remove event handler method:_ remove_click(handler)

_Raise event method:_ raise_click()



**populated**

 Fires when tab populating is performed 

_Add event handler method:_ add_populated(handler)

_Remove event handler method:_ remove_populated(handler)

_Raise event method:_ raise_populated()



**populating**

 Fires when tab populating begins 

_Add event handler method:_ add_populating(handler)

_Remove event handler method:_ remove_populating(handler)

_Raise event method:_ raise_populating()
