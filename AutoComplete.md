


# AutoCompleteExtender ([demo](http://ajaxcontroltoolkit.devexpress.com/AutoComplete/AutoComplete.aspx))

 AutoComplete extends any ASP.NET TextBox control. It associates that control with a popup panel to display words that begin with the prefix that is entered into the text box. 



## Properties

| Name | Description |
| --- | --- |
| CompletionInterval |  Time in milliseconds when the timer will kick in to get suggestions using the web service. The default is 1000  |
| CompletionListCssClass |  A CSS class that will be used to style the completion list flyout.  |
| CompletionListElementID |  ID of an element that will serve as the completion list.  |
| CompletionListHighlightedItemCssClass |  A CSS class that will be used to style a highlighted item in the autocomplete list.  |
| CompletionListItemCssClass |  A CSS class that will be used to style an item in the autocomplete list.  |
| CompletionSetCount |  A number of suggestions to be provided. The default is 10  |
| ContextKey |  User/page specific context provided to an optional overload of the web method described by ServiceMethod/ServicePath. If the context key is used, it should have the same signature with an additional parameter named contextKey of a string type.  |
| DelimiterCharacters |  The character(s) used to separate words for autocomplete  |
| EnableCaching |  A flag to denote whether client-side caching is enabled. The default is true.  |
| FirstRowSelected |  Determines if the first row of the Search Results is selected by default. The default is false.  |
| MinimumPrefixLength |  Minimum length of text before the webservice provides suggestions. The default is 3  |
| OnClientHidden |  A handler attached to the client-side hidden event  |
| OnClientHiding |  A handler attached to the client-side hiding event  |
| OnClientItemOut |  A handler attached to the client-side itemOut event  |
| OnClientItemOver |  A handler attached to the client-side itemOver event  |
| OnClientItemSelected |  A handler attached to the client-side itemSelected event  |
| OnClientPopulated |  A handler attached to the client-side populated event  |
| OnClientPopulating |  A handler attached to the client-side populating event  |
| OnClientShowing |  A handler attached to the client-side showing event  |
| OnClientShown |  A handler attached to the client-side shown event  |
| OnHide |  OnHide animation  |
| OnShow |  OnShow animation  |
| ServiceMethod |  The web service method to be called  |
| ServicePath |  The path to the web service that the extender will pull the word/sentence completions from. If this is not provided, the service method should be a page method.  |
| ShowOnlyCurrentWordInCompletionListItem |  If delimiter characters are specified and ShowOnlyCurrentWordInCompletionListItem is set to true, then the completion list displays suggestions just for the current word, otherwise, it displays the whole string that will show up in the TextBox if that item is selected, which is the current default. The default is false.  |
| UseContextKey |  Whether or not the ContextKey property should be used. This will be automatically enabled if the ContextKey property is ever set (on either the client or the server). If the context key is used, it should have the same signature with an additional parameter named contextKey of a string type.  |


## Methods

**CreateAutoCompleteItem(text, value)**

 Creates a serialized JSON object representing a text/value pair that can be returned by the webservice 

_Params:_

* **text**
    * _Type:_ String
    * _Description:_ Text part


* **value**
    * _Type:_ String
    * _Description:_ Value part


## Client properties

**completionInterval**

 Auto completion timer interval in milliseconds. The default is 1000 

_Getter name:_ get_completionInterval()

_Setter name:_ set_completionInterval(value)



**completionList**

 List dom element 

_Getter name:_ get_completionList()

_Setter name:_ set_completionList(value)



**completionListCssClass**

 A CSS class name that will be used to style the completion list element. 

_Getter name:_ get_completionListCssClass()

_Setter name:_ set_completionListCssClass(value)



**completionListElementID**

 ID of the completion div element 

_Getter name:_ get_completionListElementID()

_Setter name:_ set_completionListElementID(value)



**completionListItemCssClass**

 A CSS class name that will be used to style an item in the completion list. 

_Getter name:_ get_completionListItemCssClass()

_Setter name:_ set_completionListItemCssClass(value)



**completionSetCount**

 Maximum completion set size. The default is 10 

_Getter name:_ get_completionSetCount()

_Setter name:_ set_completionSetCount(value)



**contextKey**

 User/page specific context provided to an optional overload of the web method described by ServiceMethod/ServicePath. If the context key is used, it should have the same signature with an additional parameter named contextKey of a string type. 

_Getter name:_ get_contextKey()

_Setter name:_ set_contextKey(value)



**delimiterCharacters**

 The character(s) used to seperate words for autocomplete 

_Getter name:_ get_delimiterCharacters()

_Setter name:_ set_delimiterCharacters(value)



**enableCaching**

 Whether suggestions retrieved from the webservice should be cached 

_Getter name:_ get_enableCaching()

_Setter name:_ set_enableCaching(value)



**firstRowSelected**

 A flag to determine if the first option in the flyout is selected or not. The default is false 

_Getter name:_ get_firstRowSelected()

_Setter name:_ set_firstRowSelected(value)



**get_onHide**

 Generic OnHide Animation's JSON definition 

_Getter name:_ get_onHide()

_Setter name:_ set_onHide(value)



**highlightedItemCssClass**

 A CSS class name that will be used to style a highlighted item in the list. 

_Getter name:_ get_highlightedItemCssClass()

_Setter name:_ set_highlightedItemCssClass(value)



**isMultiWord**

 Whether the behavior is currently in multi-word mode 

_Getter name:_ get_isMultiword()



**minimumPrefixLength**

 Minimum text prefix length required to call the webservice. The default is 3 

_Getter name:_ get_minimumPrefixLength()

_Setter name:_ set_minimumPrefixLength(value)



**onHideBehavior**

 Generic OnHide Animation's behavior 

_Getter name:_ get_onHideBehavior()



**onShow**

 Generic OnShow Animation's JSON definition 

_Getter name:_ get_onShow()

_Setter name:_ set_onShow(value)



**onShowBehavior**

 Generic OnShow Animation's behavior 

_Getter name:_ get_onShowBehavior()



**serviceMethod**

 Web service method 

_Getter name:_ get_serviceMethod()

_Setter name:_ set_serviceMethod(value)



**servicePath**

 Web service url 

_Getter name:_ get_servicePath()

_Setter name:_ set_servicePath(value)



**showOnlyCurrentWordInCompletionListItem**

 If Delimiter characters are specified and showOnlyCurrentWordInCompletionListItem is set to true, then the completion list displays suggestions just for the current word, otherwise, it displays the whole string that will show up in the TextBox if that item is selected, which is the current default. The default is false 

_Getter name:_ get_showOnlyCurrentWordInCompletionListItem()

_Setter name:_ set_showOnlyCurrentWordInCompletionListItem(value)



**useContextKey**

 Whether or not the ContextKey property should be used. This will be automatically enabled if the ContextKey property is ever set (on either the client or the server). If the context key is used, it should have the same signature with an additional parameter named contextKey of a string type. The default is false 

_Getter name:_ get_useContextKey()

_Setter name:_ set_useContextKey(value)



## Client methods

**hidePopup()**

 Hides the completion list popup 



**onHide()**

 Play the OnHide animation 



**onShow()**

 Play the OnShow animation 



**showPopup()**

 Shows the completion list popup 



## Client events

**hidden**

 Occurs when a control is hidden. 

_Add event handler method:_ add_hidden(handler)

_Remove event handler method:_ remove_hidden(handler)

_Raise event method:_ raise_hidden()



**hiding**

 Occurs when a control is hiding. 

_Add event handler method:_ add_hiding(handler)

_Remove event handler method:_ remove_hiding(handler)

_Raise event method:_ raise_hiding()



**itemOut**

 Occurs when the mouse cursor is out of the item. 

_Add event handler method:_ add_itemOut(handler)

_Remove event handler method:_ remove_itemOut(handler)

_Raise event method:_ raise_itemOut()



**itemOver**

 Occurs when the mouse cursor is over item. 

_Add event handler method:_ add_itemOver(handler)

_Remove event handler method:_ remove_itemOver(handler)

_Raise event method:_ raise_itemOver()



**itemSelected**

 Occurs when an item is selected. 

_Add event handler method:_ add_itemSelected(handler)

_Remove event handler method:_ remove_itemSelected(handler)

_Raise event method:_ raise_itemSelected()



**populated**

 Occurs when a control is populated. 

_Add event handler method:_ add_populated(handler)

_Remove event handler method:_ remove_populated(handler)

_Raise event method:_ raise_populated()



**populating**

 Occurs when a control is populating. 

_Add event handler method:_ add_populating(handler)

_Remove event handler method:_ remove_populating(handler)

_Raise event method:_ raise_populating()



**showing**

 Occurs when a control is showing. 

_Add event handler method:_ add_showing(handler)

_Remove event handler method:_ remove_showing(handler)

_Raise event method:_ raise_showing()



**shown**

 Occurs when a control is shown. 

_Add event handler method:_ add_shown(handler)

_Remove event handler method:_ remove_shown(handler)

_Raise event method:_ raise_shown()
