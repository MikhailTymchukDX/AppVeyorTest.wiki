


# TabContainer ([demo](http://ajaxcontroltoolkit.devexpress.com/Tabs/Tabs.aspx))

 TabContainer is an ASP.NET AJAX Control, which creates a set of tabs that can be used to organize page content. TabContainer is a host for a number of TabPanel controls. 



## Properties

| Name | Description |
| --- | --- |
| ActiveTab |  The current active tab  |
| ActiveTabIndex |  The first tab to show  |
| ActiveTabIndexForClient |  The first tab to show _**Remarks:**_ _For the client side_ |
| AutoPostBack |  Make an auto postback from JavaScript when a tab index changes  |
| CssClass |  The CSS class override used to define custom look and feel for tabs _**Remarks:**_ _See the Tabs Theming section for more details_ |
| Height |  Height of a tab body (does not include TabPanel headers)  |
| OnClientActiveTabChanged |  Fires on the client side when a tab is changed  |
| OnDemand |  Determines whether or not to render/load precise tabs on demand or all tabs on page load  |
| ScrollBars |  Determines whether or not to display scrollbars (None, Horizontal, Vertical, Both, Auto) in the TabContainer body  |
| Tabs |  A collection of tabs  |
| TabStripPlacement |  Determines whether or not to render tabs on top of the container or below (Top, Bottom)  |
| UniqueID |  AutoPostback ID  |
| UseVerticalStripPlacement |  Determines whether or not to render tabs on the left or right side of the container  |
| VerticalStripWidth |  Width of tab panels when tabs are displayed vertically  |
| Width |  Width of the tab body  |


## Events

**ActiveTabChanged**

 Fires on the server side when a tab is changed after a postback 



## Client properties

**activeTab**

 The currently active tab 

_Getter name:_ get_activeTab()

_Setter name:_ set_activeTab(value)



**activeTabIndex**

 The first tab to show 

_Getter name:_ get_activeTabIndex()

_Setter name:_ set_activeTabIndex(value)



**autoPostBackId**

 AutoPostback ID 

_Getter name:_ get_autoPostBackId()

_Setter name:_ set_autoPostBackId(value)



**onDemand**

 Determines whether or not to render/load tabs on demand or all tabs on page load 

_Getter name:_ get_onDemand()

_Setter name:_ set_onDemand(value)



**scrollBars**

 Determines whether or not to display scrollbars (None, Horizontal, Vertical, Both, Auto) in the TabContainer body 

_Getter name:_ get_scrollBars()

_Setter name:_ set_scrollBars(value)



**tabs**

 A collection of tabs 

_Getter name:_ get_tabs()



**tabStripPlacement**

 Determines whether or not to render tabs on top of the container or below (Top, Bottom) 

_Getter name:_ get_tabStripPlacement()

_Setter name:_ set_tabStripPlacement(value)



**useVerticalStripPlacement**

 Determines whether or not to render tabs on the left or right side of the container 

_Getter name:_ get_useVerticalStripPlacement()

_Setter name:_ set_useVerticalStripPlacement(value)



## Client methods

**getFirstTab(includeDisabled)**

 Returns TabContainer's first tab 

_Params:_

* **includeDisabled**
    * _Type:_ Boolean
    * _Description:_ Include disabled tabs


**getLastTab(includeDisabled)**

 Returns TabContainer's last tab 

_Params:_

* **includeDisabled**
    * _Type:_ Boolean
    * _Description:_ Include disabled tabs


**getNearestTab(includeDisabled)**

 Returns TabContainer's nearest tab 

_Params:_

* **includeDisabled**
    * _Type:_ Boolean
    * _Description:_ Include disabled tabs


**getNextTab(includeDisabled)**

 Returns TabContainer's next tab 

_Params:_

* **includeDisabled**
    * _Type:_ Boolean
    * _Description:_ Include disabled tabs


**getPreviousTab(includeDisabled)**

 Returns TabContainer's previous tab 

_Params:_

* **includeDisabled**
    * _Type:_ Boolean
    * _Description:_ Include disabled Tabs


**saveClientState()**

 Saves JSON state serialized on the client side 



## Client events

**activeTabChanged**

 Fires when a tab is changed 

_Add event handler method:_ add_activeTabChanged(handler)

_Remove event handler method:_ remove_activeTabChanged(handler)

_Raise event method:_ raise_activeTabChanged()
