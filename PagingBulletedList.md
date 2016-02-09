


# PagingBulletedListExtender ([demo](http://ajaxcontroltoolkit.devexpress.com/PagingBulletedList/PagingBulletedList.aspx))

 PagingBulletedList is an ASP.NET AJAX extender that can be attached to an ASP.NET BulletedList control and provide client-side sorted paging. It is very flexible and lets you specify either the number of characters used in the heading indices or the maximum number of items to display per index. If the input is not sorted (either on the server or client), it will generate more header indices but still function appropriately. 



## Properties

| Name | Description |
| --- | --- |
| ClientSort |  Determines whether or not items should be sorted on the client side  |
| Height |  Bulleted list height  |
| IndexSize |  The number of characters in index headings (ignored if MaxItemPerPage is set)  |
| MaxItemPerPage |  Maximum number of items per page (ignores the IndexSize property)  |
| SelectIndexCssClass |  A CSS class for the selected index  |
| Separator |  Separator text to be placed between indices  |
| UnselectIndexCssClass |  A CSS class for indices that aren't selected  |


## Client properties

**clientSort**

 Determines whether or not items should be sorted on the client side 

_Getter name:_ get_clientSort()

_Setter name:_ set_clientSort(value)



**height**

 Bulleted list height 

_Getter name:_ get_height()

_Setter name:_ set_height(value)



**indexSize**

 The number of characters in the index headings (ignored if MaxItemPerPage is set) 

_Getter name:_ get_indexSize()

_Setter name:_ set_indexSize(value)



**maxItemPerPage**

 Maximum number of items per page (ignores the IndexSize property) 

_Getter name:_ get_maxItemPerPage()

_Setter name:_ set_maxItemPerPage(value)



**selectIndexCssClass**

 A CSS class for the selected index 

_Getter name:_ get_selectIndexCssClass()

_Setter name:_ set_selectIndexCssClass(value)



**separator**

 Separator text to be placed between indices 

_Getter name:_ get_separator()

_Setter name:_ set_separator(value)



**tabIndex**

 DOM elements of the indices 

_Getter name:_ get_tabIndex()



**tabValue**

 DOM elements of items to display for each index 

_Getter name:_ get_tabValue()



**unselectIndexCssClass**

 A CSS class for indices that aren't selected 

_Getter name:_ get_unselectIndexCssClass()

_Setter name:_ set_unselectIndexCssClass(value)



## Client events

**indexChanged**

 Fires when the selected index changes 

_Add event handler method:_ add_indexChanged(handler)

_Remove event handler method:_ remove_indexChanged(handler)

_Raise event method:_ raise_indexChanged()
