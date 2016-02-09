


# CalendarExtender ([demo](http://ajaxcontroltoolkit.devexpress.com/Calendar/Calendar.aspx))

 The Calendar control extender can be attached to any ASP.NET TextBox control. It provides client-side date-picking functionality with a customizable date format and UI in a popup control. 



## Properties

| Name | Description |
| --- | --- |
| Animated |  Sets whether or not changing modes is animated. The default value is true  |
| ClearTime |  Sets whether or not time should be cleared in edited date/time. The default value is false  |
| CssClass |  The name of the Cascading Style Sheet class used to style the calendar.  |
| DaysModeTitleFormat |  A format string used to display the Days Mode Title. The default value is MMMM, yyyy.  |
| DefaultView |  The default view of the calender. The default value is Days.  |
| EnabledOnClient |  Sets whether or not this behavior is available for the current element. The default value is true  |
| EndDate |  The end date for a range.  |
| FirstDayOfWeek |  The first day of the week. The default value is Default  |
| Format |  A format string used to display the selected date. The default value is d  |
| OnClientDateSelectionChanged |  A script that is executed when a new date is selected.  |
| OnClientHidden |  A client script that is executed immediately after the calendar is hidden.  |
| OnClientHiding |  A client script that is executed immediately before the calendar is hidden.  |
| OnClientShowing |  A client script that is executed immediately before the calendar is displayed.  |
| OnClientShown |  A client script that is executed immediately after the calendar is displayed.  |
| PopupButtonID |  The ID of a control to show the calendar popup when clicked. If this value is not set, the calendar will pop up when the textbox receives focus.  |
| PopupPosition |  The popup position of the calendar. The default value is BottomLeft.  |
| SelectedDate |  The date that the calendar is initialized with.  |
| StartDate |  The start date for a range.  |
| TodaysDateFormat |  A format string used to display today's date. The default value is MMMM d, yyyy.  |


## Client properties

**animated**

 Sets whether or not changing modes is animated. The default is true 

_Getter name:_ get_animated()

_Setter name:_ set_animated(value)



**button**

 The button to use to show the calendar (optional). 

_Getter name:_ get_button()

_Setter name:_ set_button(value)



**clearTime**

 Determines whether or not time should be cleared in the edited date/time. The default is false 

_Getter name:_ get_clearTime()

_Setter name:_ set_clearTime(value)



**cssClass**

 The name of a CSS class used to style the calendar. The default value is ajax\_\_calendar 

_Getter name:_ get_cssClass()

_Setter name:_ set_cssClass(value)



**dayCell**

 Gets a day cell at the specified row or column 

_Getter name:_ get_dayCell()



**daysModeTitleFormat**

 A format string used to display Days Mode Title. The default value is MMMM, yyyy. 

_Getter name:_ get_daysModeTitleFormat()

_Setter name:_ set_daysModeTitleFormat(value)



**defaultView**

 The default view of the calender. The default value is Days. 

_Getter name:_ get_defaultView()

_Setter name:_ set_defaultView(value)



**enabled**

 Determines whether or not this behavior is available for the current element. 

_Getter name:_ get_enabled()

_Setter name:_ set_enabled(value)



**endDate**

 The end date for a range. 

_Getter name:_ get_endDate()

_Setter name:_ set_endDate(value)



**firstDayOfWeek**

 The first day of the week. The default value is Default 

_Getter name:_ get_firstDayOfWeek()

_Setter name:_ set_firstDayOfWeek(value)



**format**

 A format string used to display the selected date. The default value is d 

_Getter name:_ get_format()

_Setter name:_ set_format(value)



**isOpen**

 Determines whether or not the calendar is open. The default value is false 

_Getter name:_ get_isOpen()



**popupPosition**

 The popup position of the calendar. The default is BottomLeft 

_Getter name:_ get_popupPosition()

_Setter name:_ set_popupPosition(value)



**selectedDate**

 A date that the calendar is initialized with. 

_Getter name:_ get_selectedDate()

_Setter name:_ set_selectedDate(value)



**startDate**

 The start date for the range. 

_Getter name:_ get_startDate()

_Setter name:_ set_startDate(value)



**todayButton**

 The button used to select today's date. 

_Getter name:_ get_todayButton()



**todaysDate**

 The date to use for "Today". 

_Getter name:_ get_todaysDate()

_Setter name:_ set_todaysDate(value)



**todaysDateFormat**

 A format string used to display today's date. The default value is MMMM d, yyyy. 

_Getter name:_ get_todaysDateFormat()

_Setter name:_ set_todaysDateFormat(value)



**visibleDate**

 The date currently visible in the calendar. 

_Getter name:_ get_visibleDate()

_Setter name:_ set_visibleDate(value)



## Client methods

**blur()**

 Blurs the calendar. 



**focus()**

 Focuses the calendar. 



**hide()**

 Hides the calendar. 



**show()**

 Shows the calendar. 



## Client events

**dateSelectionChanged**

 Fires when calendar date selection is changed. 

_Add event handler method:_ add_dateSelectionChanged(handler)

_Remove event handler method:_ remove_dateSelectionChanged(handler)

_Raise event method:_ raise_dateSelectionChanged()



**hidden**

 Fires after the calendar is hidden. 

_Add event handler method:_ add_hidden(handler)

_Remove event handler method:_ remove_hidden(handler)

_Raise event method:_ raise_hidden()



**hiding**

 Fires when the calendar is being hidden. 

_Add event handler method:_ add_hiding(handler)

_Remove event handler method:_ remove_hiding(handler)

_Raise event method:_ raise_hiding()



**showing**

 Fires when the calendar is being shown. 

_Add event handler method:_ add_showing(handler)

_Remove event handler method:_ remove_showing(handler)

_Raise event method:_ raise_showing()



**shown**

 Fires after the calendar is shown. 

_Add event handler method:_ add_shown(handler)

_Remove event handler method:_ remove_shown(handler)

_Raise event method:_ raise_shown()

