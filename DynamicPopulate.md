


# DynamicPopulateExtender ([demo](http://ajaxcontroltoolkit.devexpress.com/DynamicPopulate/DynamicPopulate.aspx))

 DynamicPopulate is an extender that replaces the control content with the result of the Web service or a page method call. 



## Properties

| Name | Description |
| --- | --- |
| CacheDynamicResults |  Determines if the dynamic population result should be cached and not fetched again after the first load. The default is false  |
| ClearContentsDuringUpdate |  Determines if HTML content of a target element should be cleared when the update begins.  |
| ContextKey |  A key that you can pass to the Web service call, such as an ID. This is optional.  |
| CustomScript |  CustomScript can be used to evaluate a JavaScript function that will return a string to populate the control. This script method must return a string and will be called instead of the Service or Page method.  |
| PopulateTriggerControlID |  A control's ID to trigger the target population. The population will be triggered by this control's Click event.  |
| ServiceMethod |  A name of a Web service or page method to call  |
| ServicePath |  A path of the web service to call. If it is blank, a page method will be called instead.  |
| UpdatingCssClass |  A CSS style to apply while the update is in progress  |


## Client properties

**cacheDynamicResults**

 A Boolean value that specifies whether or not the results of the target element population should be cached and not fetched again after the first load. 

_Getter name:_ get_cacheDynamicResults()

_Setter name:_ set_cacheDynamicResults(value)



**clearContentsDuringUpdate**

 A Boolean value that specifies whether or the target content should be cleared when the update begins. 

_Getter name:_ get_clearContentsDuringUpdate()

_Setter name:_ set_clearContentsDuringUpdate(value)



**contextKey**

 A string to pass to the Web method. 

_Getter name:_ get_contextKey()

_Setter name:_ set_contextKey(value)



**customScript**

 The script to invoke instead of calling a Web service or page method. 

_Getter name:_ get_customScript()

_Setter name:_ set_customScript(value)



**populateTriggerID**

 TA name of an element that can be clicked to trigger the target element population. 

_Getter name:_ get_populateTriggerID()

_Setter name:_ set_populateTriggerID(value)



**serviceMethod**

 The method name to call on the Web service or a page. 

_Getter name:_ get_serviceMethod()

_Setter name:_ set_serviceMethod(value)



**servicePath**

 The Web service URL to call. 

_Getter name:_ get_servicePath()

_Setter name:_ set_servicePath(value)



**updatingCssClass**

 The name of the CSS class to apply to the target during asynchronous calls. 

_Getter name:_ get_updatingCssClass()

_Setter name:_ set_updatingCssClass(value)



## Client methods

**populate(contextKey)**

 Uses dymanic content to populate the target element. 

 If an element to populate is in a data-bound repeating control, the contextKey parameter can be an ID of the current row. _Params:_

* **contextKey**
    * _Type:_ String
    * _Description:_ A string to pass to the Web service method or page method.


**setStyle(updating)**

 Sets the dislpayed style. 

_Params:_

* **updating**
    * _Type:_ Boolean
    * _Description:_ A Boolean value that specifies whether the display is being updated.


## Client events

**populated**

 Fires when populating ends. 

_Add event handler method:_ add_populated(handler)

_Remove event handler method:_ remove_populated(handler)

_Raise event method:_ raise_populated()



**populating**

 Fires when populating starts. 

_Add event handler method:_ add_populating(handler)

_Remove event handler method:_ remove_populating(handler)

_Raise event method:_ raise_populating()
