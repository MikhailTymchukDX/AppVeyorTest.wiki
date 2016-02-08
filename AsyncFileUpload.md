


# AsyncFileUpload ([demo](http://ajaxcontroltoolkit.devexpress.com/AsyncFileUpload/AsyncFileUpload.aspx))

 AsyncFileUpload is an ASP.NET AJAX Control that allows you to asynchronously upload files to the server. The file uploading results can be checked both on the server and client sides. 



## Properties

| Name | Description |
| --- | --- |
| CompleteBackColor |  The control's background color on upload complete. The default value is Lime.  |
| ContentType |  Gets the name of a file on the client that is uploaded using the control.  |
| ErrorBackColor |  The control's background color on an upload error. The default value is Red.  |
| FailedValidation |  Whether validation is failed  |
| FileBytes |  Uploaded file bytes  |
| FileContent |  Gets a Stream object that points to an uploaded file to prepare for reading the content of the file.  |
| FileName |  Gets the name of a file on the client that is uploaded using the control.  |
| HasFile |  A bool value indicating whether the control contains a file  |
| IsUploading |  Whether a file is being uploaded.  |
| OnClientUploadComplete |  The name of a javascript function executed on the client side after a file is successfully uploaded.  |
| OnClientUploadError |  The name of a javascript function executed on the client side if the file upload failed.  |
| OnClientUploadStarted |  The name of a javascript function executed on the client side if the file upload started.  |
| PersistFile |  Whether a file is stored in session. The default value is false.  |
| PostedFile |  A HttpPostedFile object that provides access to the uploaded file  |
| ThrobberID |  ID of a control that is shown while the file is being uploaded.  |
| UploaderStyle |  The control's appearance style (Traditional, Modern). The default value is Traditional.  |
| UploadingBackColor |  The control's background color when uploading is in progress. The default value is White.  |
| Width |  The control's width (Unit). The default value is 355px.  |


## Methods

**ClearAllFilesFromPersistedStore()**

 Clears all uploaded files of a current control from session. 



**ClearFileFromPersistedStore()**

 Clears all uploaded files of current control from session 



**SaveAs(fileName)**

 Saves the content of an uploaded file. 

_Params:_

* **fileName**
    * _Type:_ String
    * _Description:_ Uploaded file name


## Events

**UploadedComplete**

 Fires when the file is successfully uploaded. 



**UploadedFileError**

 Fires when the uploaded file is corrupted. 



## Client properties

**completeBackColor**

 The control's background color on upload complete. The default value - 'Lime'. 

_Getter name:_ get_completeBackColor()

_Setter name:_ set_completeBackColor(value)



**errorBackColor**

 The control's background color on upload error. The default value - 'Red'. 

_Getter name:_ get_errorBackColor()

_Setter name:_ set_errorBackColor(value)



**formName**

 Name of the form 

_Getter name:_ get_formName()

_Setter name:_ set_formName(value)



**hiddenField**

 Stores the file path. 

_Getter name:_ get_hiddenField()

_Setter name:_ set_hiddenField(value)



**innerTB**

 An inner throbber. 

_Getter name:_ get_innerTB()

_Setter name:_ set_innerTB(value)



**inputFile**

 Inputs an element with type='file'. 

_Getter name:_ get_inputFile()

_Setter name:_ set_inputFile(value)



**postBackUrl**

 Url that receives posted data relative to the form. 

_Getter name:_ get_postBackUrl()

_Setter name:_ set_postBackUrl(value)



**postBackUrl**

 A name of the form. 

_Getter name:_ get_postBackUrl()

_Setter name:_ set_postBackUrl(value)



**throbber**

 The control that is shown while the file is being uploaded. 

_Getter name:_ get_throbber()

_Setter name:_ set_throbber(value)



**uploadingBackColor**

 The control's background color when uploading is in progress. The default value - 'White'. 

_Getter name:_ get_uploadingBackColor()

_Setter name:_ set_uploadingBackColor(value)



## Client methods

**setThrobber(value)**

 Set throbber visual style 

_Params:_

* **value**
    * _Type:_ String
    * _Description:_ Visual style value


## Client events

**uploadComplete**

 Occurs when file uploading is completed. 

_Add event handler method:_ add_uploadComplete(handler)

_Remove event handler method:_ remove_uploadComplete(handler)

_Raise event method:_ raise_uploadComplete()



**uploadError**

 Fires when file uploading encounters an error 

_Add event handler method:_ add_uploadError(handler)

_Remove event handler method:_ remove_uploadError(handler)

_Raise event method:_ raise_uploadError()



**uploadStarted**

 Occurs when file uploading starts. 

_Add event handler method:_ add_uploadStarted(handler)

_Remove event handler method:_ remove_uploadStarted(handler)

_Raise event method:_ raise_uploadStarted()
