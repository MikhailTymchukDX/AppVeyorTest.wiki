


# ComboBox ([demo](http://ajaxcontroltoolkit.devexpress.com/ComboBox/ComboBox.aspx))

 Like AutoCompleteExtender, a combo box is an ASP.NET AJAX control that combines the flexibility of the TextBox with a list of options from which users are able to choose. 



## Properties

| Name | Description |
| --- | --- |
| AutoCompleteMode |  Determines how the ComboBox automatically completes typed text. _**Remarks:**_ _When Suggest is specified, the ComboBox will show a list, highlight the first matched item, and if necessary, scroll the list to show the highlighted item. If Append is specified, the ComboBox will append the remainder of the first matched item to the user-typed text and highlight the appended text. When SuggestAppend is specified, both of the above behaviors are applied. If None (the default value) is specified, the ComboBox' auto-complete behaviors are disabled._ |
| AutoPostBack |  Determines whether or not AutoPostBack should be used.  |
| BackColor |  A background color.  |
| BorderColor |  The ComboBox border color.  |
| BorderStyle |  The ComboBox border style.  |
| BorderWidth |  The ComboBox border width.  |
| CaseSensitive |  Specifies whether or not user-typed text matches items in the list in a case-sensitive manner. The default is false.  |
| DropDownStyle |  Determines whether or not a user is allowed to enter text that does not match an item in the list and if the list is always displayed. _**Remarks:**_ _If "DropDownList" is specified, users are not allowed to enter text that does not match an item in the list. When "DropDown" (the default value) is specified, any text is allowed. If "Simple" is specified, any text is allowed and the list is always displayed regardless of the AutoCompleteMode property value._ |
| Enabled |  Determines whether or not the ComboBox is enabled.  |
| Font |  The ComboBox control font.  |
| ForeColor |  A foreground color.  |
| Height |  ComboBox height.  |
| ItemInsertLocation |  Determines if to "Append" or "Prepend" new items when they are inserted into the list or insert them in an "Ordinal" manner (alphabetically) based on the item Text or Value. The default is "Append"  |
| ListItemHoverCssClass |  When specified, replaces default styles applied to highlighted items in the list with a custom css class.  |
| MaxLength |  Specifies maximum length of the associated TextBox control.  |
| RenderMode |  Specifies whether or not the ComboBox is rendered as an Inline or Block level HTML element. The default is Inline.  |
| SelectedIndex |  The ComboBox selected item index.  |
| TabIndex |  The ComboBox tab index.  |
| Width |  ComboBox width.  |


## Methods

**RaisePostDataChangedEvent()**

 Raises PostDataChangeEvent. 



**RenderControl(writer)**

 Renders a control. 

_Params:_

* **writer**
    * _Type:_ 
    * _Description:_ HTML text writer


**ResolveControl(controlId)**

 Resolves a control 

_Params:_

* **controlId**
    * _Type:_ 
    * _Description:_ ID of the control


## Events

**ItemInserted**

 Fires when an item is inserted. 



**ItemInserting**

 Fires on inserting an item. 



## Client properties

**autoCompleteMode**

 Determines how the ComboBox automatically completes typed text. 

_Getter name:_ get_autoCompleteMode()

_Setter name:_ set_autoCompleteMode(value)



**autoPostBack**

 Determined whether or not to use AutoPostBack. 

_Getter name:_ get_autoPostBack()

_Setter name:_ set_autoPostBack(value)



**buttonControl**

 A Button control. 

_Getter name:_ get_buttonControl()

_Setter name:_ set_buttonControl(value)



**caseSensitive**

 Specifies whether user-typed text matches items in the list in a case-sensitive manner. The default is false. 

_Getter name:_ get_caseSensitive()

_Setter name:_ set_caseSensitive(value)



**comboTableControl**

 A ComboBox table control. 

_Getter name:_ get_comboTableControl()

_Setter name:_ set_comboTableControl(value)



**dropDownStyle**

 Determines whether or not a user is allowed to enter text that does not match an item in the list and if the list is always displayed. 

_Getter name:_ get_dropDownStyle()

_Setter name:_ set_dropDownStyle(value)



**hiddenFieldControl**

 A hidden field control. 

_Getter name:_ get_hiddenFieldControl()

_Setter name:_ set_hiddenFieldControl(value)



**listItemHoverCssClass**

 When specified, replaces the default styles applied to highlighted items in the list with a custom css class. 

_Getter name:_ get_listItemHoverCssClass()

_Setter name:_ set_listItemHoverCssClass(value)



**optionListControl**

 An OptionList control. 

_Getter name:_ get_optionListControl()

_Setter name:_ set_optionListControl(value)



**selectedIndex**

 The ComboBox selected item index. 

_Getter name:_ get_selectedIndex()

_Setter name:_ set_selectedIndex(value)



**textBoxControl**

 A TextBox control. 

_Getter name:_ get_textBoxControl()

_Setter name:_ set_textBoxControl(value)



## Client events

**selectedIndexChanged**

 An event handler rised when selected index changed 

_Add event handler method:_ add_selectedIndexChanged(handler)

_Remove event handler method:_ remove_selectedIndexChanged(handler)

_Raise event method:_ raise_selectedIndexChanged()
