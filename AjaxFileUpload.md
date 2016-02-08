


# AjaxFileUpload ([demo](http://ajaxcontroltoolkit.devexpress.com/AjaxFileUpload/AjaxFileUpload.aspx))

 AjaxFileUpload is an ASP.NET AJAX Control that allows you to asynchronously upload files to the server. 



## Properties

| Name | Description |
| --- | --- |
| AllowedFileTypes |  A comma-separated list of allowed file extensions. The default is an empty string.  |
| ChunkSize |  The size of a chunk used by HTML5 to upload large files in bytes. The default is 4096.  |
| ClearFileListAfterUpload |  Whether or not to hide file upload list container after the uploading finished  |
| IsInFileUploadPostBack |  This will be true when a postback will be performed from the control. This can be used to avoid execution of unnecessary code during a partial postback. The default is false.  |
| MaximumNumberOfFiles |  A maximum number of files in an upload queue. The default is 10.  |
| Mode |  How AjaxFileUpload displays a progress bar. The default is Auto.  |
| OnClientUploadComplete |  The name of a JavaScript function executed on the client side after a file is uploaded successfully.  |
| OnClientUploadCompleteAll |  The client script that executes when all of files in queue uploaded, or when user hits Cancel button to stop uploading  |
| OnClientUploadError |  The name of a JavaScript function executed on the client side if the file upload failed.  |
| OnClientUploadStart |  The name of a JavaScript function executed on the client side before any files are uploaded.  |
| ServerPollingSupport |  Whether or not AjaxFileUpload supports server polling.  |
| ThrobberID |  The ID of a control that is shown on the file upload. The throbber image is displayed for browsers that do not support the HTML5 File API or server-side polling.  |
| UseAbsoluteHandlerPath |  Whether or not to use absolute path for AjaxFileUploadHandler  |


## Methods

**SaveAs(fileName)**

 Saves the uploaded file with the specified file name 

_Params:_

* **fileName**
    * _Type:_ String
    * _Description:_ Name of the file to save


## Events

**UploadComplete**

 An event raised when the file upload is complete. 



**UploadCompleteAll**

 An event handler that will be raised when the UploadComplete event is raised in all files in an upload queue, or when a user presses the Cancel button to stop uploading. 



**UploadStart**

 An event raised when the file upload starts. 



## Client properties

**allowedFileTypes**

 A comma-separated list of allowed file extensions. 

_Getter name:_ get_allowedFileTypes()

_Setter name:_ set_allowedFileTypes(value)



**chunkSize**

 The size of a chunk used by HTML5 to upload a large file in bytes. 

_Getter name:_ get_chunkSize()

_Setter name:_ set_chunkSize(value)



**clearQueueContainerAfterUpload**

 Whether or not to hide the file upload list container after uploading finished 

_Getter name:_ get_clearQueueContainerAfterUpload()

_Setter name:_ set_clearQueueContainerAfterUpload(value)



**maximumNumberOfFiles**

 A maximum number of files in an upload queue. Default value is 10. 

_Getter name:_ get_maximumNumberOfFiles()

_Setter name:_ set_maximumNumberOfFiles(value)



**mode**

 How AjaxFileUpload displays a progress bar. 

_Getter name:_ get_mode()

_Setter name:_ set_mode(value)



**postBackUrl**

 A url of the page where the control is located. 

_Getter name:_ get_postBackUrl()

_Setter name:_ set_postBackUrl(value)



**serverPollingSupport**

 Whether or not AjaxFileUpload supports server polling. 

_Getter name:_ get_serverPollingSupport()

_Setter name:_ set_serverPollingSupport(value)



**throbber**

 A control that is shown while a file is uploading. The throbber image is displayed for browsers that do not support the HTML5 File API or server-side polling. 

_Getter name:_ get_throbber()

_Setter name:_ set_throbber(value)



**useAbsoluteHandlerPath**

 Whether or not to use absolute path for AjaxFileUploadHandler 

_Getter name:_ get_useAbsoluteHandlerPath()

_Setter name:_ set_useAbsoluteHandlerPath(value)



## Client methods

**addFileToQueue(item)**

 The processor will call this method to add a selected file to the queue. It will return true if a file item is successfully added, otherwise, it returnes false. 

_Params:_

* **item**
    * _Type:_ Object
    * _Description:_ File to add to the queue


**attachEvents(elements)**

 Attaches the click event hanlder to an upload button. 

_Params:_

* **elements**
    * _Type:_ Object
    * _Description:_ Collection of AjaxFileUpload visual elements


**cancelUpload()**

 Cancels upload process. 



**confirmFileIsInvalid(fileItem)**

 Sends alert to a user that the file type is not acceptable. The processor uses this method after validation. 

_Params:_

* **fileItem**
    * _Type:_ Object
    * _Description:_ File trying to be added to queue


**done()**

 Call this method when all files has been uploaded. This method will reset states of the control. 



**doneAndUploadNextFile(fileItem)**

 Marks fileItem as uploaded, and uploads the next file in a queue. 

_Params:_

* **fileItem**
    * _Type:_ Object
    * _Description:_ Uploaded file


**enableControls(enable)**

 If set to true, it will set the control state to enabled (ready to upload), otherwise the control will be disabled and the button state turns to the Cancel button. 

_Params:_

* **enable**
    * _Type:_ Boolean
    * _Description:_ true to enable controls, otherwise false


**fileTypeIsValid(fileType)**

 Checks whether the file type is allowed to be uploaded by checking it against the AlowedFileTypes property. 

_Params:_

* **fileType**
    * _Type:_ String
    * _Description:_ File extension


**getCurrentFileItem()**

 Gets a file item based on the current file id. 



**getFileItem(id)**

 Get file in upload queue by ID 

_Params:_

* **id**
    * _Type:_ Number
    * _Description:_ File ID


**getNextFile()**

 Gets a file in an upload queue by id. 



**removeFileFromQueueHandler(e)**

 Removes a file from the queue and updates user interface. 

_Params:_

* **e**
    * _Type:_ Sys.Extended.UI.AjaxFileUpload.Item
    * _Description:_ An item to remove


**setAsUploading(fileItem)**

 Sets the file item status to uploading. 

_Params:_

* **fileItem**
    * _Type:_ Sys.Extended.UI.AjaxFileUpload.Item
    * _Description:_ Uploading file


**setDefaultElementsLayout(elements)**

 Sets default elements layout during initializing. 

_Params:_

* **elements**
    * _Type:_ Object
    * _Description:_ Elements to set up


**setFileStatus(fileItem, fileStatusText, text)**

 Sets file item status text. 

_Params:_

* **fileItem**
    * _Type:_ Sys.Extended.UI.AjaxFileUpload.Item
    * _Description:_ Uploading file


* **fileStatusText**
    * _Type:_ String
    * _Description:_ Text displayed in file info container


* **text**
    * _Type:_ String
    * _Description:_ Text displayed in status bar


**setPercent(percent)**

 Sets upload percentage. 

_Params:_

* **percent**
    * _Type:_ Number
    * _Description:_ Upload percent


**setStatusMessage(msg)**

 Sets a message in a status bar. 

_Params:_

* **msg**
    * _Type:_ String
    * _Description:_ Text to set


## Client events

**uploadComplete**

 Occurs when the file upload completes. 

_Add event handler method:_ add_uploadComplete(handler)

_Remove event handler method:_ remove_uploadComplete(handler)

_Raise event method:_ raise_uploadComplete()



**uploadCompleteAll**

 An event handler that will be raised when the UploadComplete event is raised in all files in an upload queue, or when a user presses the Cancel button to stop uploading. 

_Add event handler method:_ add_uploadCompleteAll(handler)

_Remove event handler method:_ remove_uploadCompleteAll(handler)

_Raise event method:_ raise_uploadCompleteAll()



**uploadError**

 An event handler raised when an upload error occurs. 

_Add event handler method:_ add_uploadError(handler)

_Remove event handler method:_ remove_uploadError(handler)

_Raise event method:_ raise_uploadError()



**uploadStart**

 Occurs when the file upload starts 

_Add event handler method:_ add_uploadStart(handler)

_Remove event handler method:_ remove_uploadStart(handler)

_Raise event method:_ raise_uploadStart()
