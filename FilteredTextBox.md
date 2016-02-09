


# FilteredTextBoxExtender ([demo](http://ajaxcontroltoolkit.devexpress.com/FilteredTextBox/FilteredTextBox.aspx))

 FFilteredTextBox is an extender that either allows users to enter only characters that you define into a text box or prevents users from entering specified characters. 

 Note that as the extender relies on JavaScript, you should never assume that data that is sent to the server consists only of allowed characters. Always perform server-side validation check on data that is sent from the client. 

## Properties

| Name | Description |
| --- | --- |
| FilterInterval |  An integer that specifies an interval in milliseconds, in which the field's content is filtered. _**Remarks:**_ _The default is 250_ |
| FilterMode |  A filter mode to apply. Supported values are ValidChars and InvalidChars. If the property is set to InvalidChars, FilterType must be set to Custom. ValidChars is default. _**Remarks:**_ _If the property is set to ValidChars, FilterType must be set to Custom._ |
| FilterType |  A filter type to apply that is specified as a comma-separated combination of the following values: Numbers, LowercaseLetters, UppercaseLetters, and Custom. Custom is default. _**Remarks:**_ _If Custom is specified, the ValidChars property will be used in addition to other settings, such as Numbers._ |
| InvalidChars |  A string that consists of all characters that are considered invalid for the text box when the field type is Custom. _**Remarks:**_ _If the field type is not Custom, this property value is ignored._ |
| ValidChars |  A string that consists of all characters that are considered valid for the text box when the field type is Custom. _**Remarks:**_ _If the field type is not Custom, this property value is ignored._ |


## Client properties

**filterInterval**

 An interval in milliseconds, in which the field's content is filtered. 

_Getter name:_ get_filterInterval()

_Setter name:_ set_filterInterval(value)



**filterMode**

 The Sys.Extended.UI.FilterModes object that specifies the mode to apply to a FilterTextBox instance. 

_Getter name:_ get_filterMode()

_Setter name:_ set_filterMode(value)



**filterType**

 The Sys.Extended.UI.FilterTypes object to apply to a FilterTextBox instance. 

_Getter name:_ get_filterType()

_Setter name:_ set_filterType(value)



**invalidChars**

 A string that consists of all characters that are considered invalid for the text box when the field type is Custom. 

_Getter name:_ get_invalidChars()

_Setter name:_ set_invalidChars(value)



**validChars**

 A string that consists of all characters that are considered valid for the text box when the field type is Custom. 

_Getter name:_ get_validChars()

_Setter name:_ set_validChars(value)



## Client events

**filtered**

 Fires when the TextBox is filtered. 

_Add event handler method:_ add_filtered(handler)

_Remove event handler method:_ remove_filtered(handler)

_Raise event method:_ raise_filtered()



**processKey**

 Fires when a key is processed. 

_Add event handler method:_ add_processKey(handler)

_Remove event handler method:_ remove_processKey(handler)

_Raise event method:_ raise_processKey()
