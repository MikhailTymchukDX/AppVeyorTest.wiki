


# ListSearchExtender ([demo](http://ajaxcontroltoolkit.devexpress.com/ListSearch/ListSearch.aspx))

 ListSearchExtender lets you search for items in the ListBox or DropDownList by typing. The extender performs an incremental search within the ListBox based on what has been typed so far. The prompt message that is displayed when you click the list can be customized along with its CSS class and position. 



## Properties

| Name | Description |
| --- | --- |
| IsSorted |  Indicates if items added to the List are expected to be sorted _**Remarks:**_ _The default value is false. If it is set to true, it allows code to perform a faster search instead of performing the same operation before the search_ |
| OnHide |  OnHide animation will be played each time the extender's prompt is hidden  |
| OnShow |  OnShow animation will be played each time the extender's prompt is displayed _**Remarks:**_ _The prompt will be positioned correctly but hidden. Animation can be used to display the prompt with other visual effects_ |
| PromptCssClass |  The name of a CSS class to apply to the prompt message  |
| PromptPosition |  Indicates whether the message should appear at the Top or Bottom of the ListBox. The default is Top  |
| PromptText |  A message to display when the ListBox or DropDownList receives focus _**Remarks:**_ _The default value is 'Type to search'. The PromptText is replaced by the search text typed by a user_ |
| QueryPattern |  Indicates how typed characters should be used in the search query _**Remarks:**_ _The default pattern queries for results that start with the typed word_ |
| QueryTimeout |  Indicates whether a search query should be reset after the timeout if no match is found. The default is 0 meaning no auto reset behavior  |


## Client properties

**isSorted**

 A Boolean value used to determine whether or not the list has been sorted upon population 

_Getter name:_ get_isSorted()

_Setter name:_ set_isSorted(value)



**onHide**

 A JSON definition of generic OnHide animation 

_Getter name:_ get_onHide()

_Setter name:_ set_onHide(value)



**onHideBehavior**

 The Sys.Extended.UI.Animation.GenericAnimationBehavior object containing generic OnHide animation behavior 

_Getter name:_ get_onHideBehavior()



**onShow**

 A JSON definition of generic OnShow animation 

_Getter name:_ get_onShow()

_Setter name:_ set_onShow(value)



**onShowBehavior**

 The Sys.Extended.UI.Animation.GenericAnimationBehavior object containing generic OnShow animation behavior 

_Getter name:_ get_onShowBehavior()



**promptCssClass**

 A CSS class applied to prompt when a user clicks the list 

_Getter name:_ get_promptCssClass()

_Setter name:_ set_promptCssClass(value)



**promptPosition**

 A Sys.Extended.UI.ListSearchPromptPosition value used to determine where the prompt should be positioned relative to the target control (Top (default) or Bottom) Can be Top (default) or Bottom 

_Getter name:_ get_promptPosition()

_Setter name:_ set_promptPosition(value)



**promptText**

 Prompt text displayed when a user clicks the list 

_Getter name:_ get_promptText()

_Setter name:_ set_promptText(value)



**queryPattern**

 A Sys.Extended.UI.ListSearchQueryPattern value used to determine the search query pattern to be used to find items (StartsWith (default) or Contains) 

_Getter name:_ get_queryPattern()

_Setter name:_ set_queryPattern(value)



**queryTimeout**

 The number indicating timeout in milliseconds upon which the search query will be cleared. Zero means no auto reset 

_Getter name:_ get_queryTimeout()

_Setter name:_ set_queryTimeout(value)



**raiseImmediateOnChange**

 A Boolean value indicating whether or not the OnChange event should be raised as soon as the selected element is changed when the list loses focus or when a user hits Enter 

_Getter name:_ get_raiseImmediateOnChange()

_Setter name:_ set_raiseImmediateOnChange(value)



## Client methods

**onHide()**

 Plays OnHide animation 



**onShow()**

 Plays OnShow animation 
