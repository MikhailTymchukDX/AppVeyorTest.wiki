


# SlideShowExtender ([demo](http://ajaxcontroltoolkit.devexpress.com/SlideShow/SlideShow.aspx))

 SlideShow is an extender that targets image controls and dynamically shows each image for a certain amount of time. 



## Properties

| Name | Description |
| --- | --- |
| AutoPlay |  Setting this to true will play the slideshow automatically on render  |
| ContextKey |  User/page specific context provided to an optional overload of the web method described by ServiceMethod/ServicePath _**Remarks:**_ _If the context key is used, it should have the same signature with an additional parameter named contextKey of the string type_ |
| ImageDescriptionLabelID |  ID of Label describing the current picture  |
| ImageHeight |  Height of the image container to animate slides smoothly from up to down or down to up  |
| ImageTitleLabelID |  ID of Label displaying the current picture's title  |
| ImageWidth |  Width of the image container to animate slides smoothly from left to right or right to left  |
| Loop |  Setting this to true will allow you to view images in a round-robin fashion  |
| NextButtonID |  ID of the button that will allow you to see the next picture  |
| PlayButtonID |  ID of the button that will allow you to play/stop the slideshow  |
| PlayButtonText |  The text to be shown in the play button to play the slideshow  |
| PlayInterval |  An interval in milliseconds between slide transitions in play mode  |
| PreviousButtonID |  ID of the button that will allow you to see the previous picture  |
| SlideShowAnimationType |  Type of animation used on changing from one slide to another _**Remarks:**_ _If you set SlideShowAnimationType to either SlideDown or SlideRight, then you must set both the Height and Width properties on the Image control being extended by the SlideShow extender_ |
| SlideShowServiceMethod |  The webservice method that will be called to supply images  |
| SlideShowServicePath |  The path to the webservice that the extender will pull the images from  |
| StopButtonText |  The text to be shown in the play button to stop the slideshow  |
| UseContextKey |  Whether or not the ContextKey property should be used _**Remarks:**_ _This will be automatically enabled if the ContextKey property is ever set (on either the client or the server). If the context key is used, it should have the same signature with an additional parameter named contextKey of the string type_ |


## Client properties

**autoPlay**

 Setting it to true will play the slideshow automatically on render 

_Getter name:_ get_autoPlay()

_Setter name:_ set_autoPlay(value)



**contextKey**

 User/page specific context provided to an optional overload of the web method described by ServiceMethod/ServicePath 

_Getter name:_ get_contextKey()

_Setter name:_ set_contextKey(value)



**imageDescriptionLabelID**

 ID of Label describing the current picture 

_Getter name:_ get_imageDescriptionLabelID()

_Setter name:_ set_imageDescriptionLabelID(value)



**imageHeight**

 Height of the image container to animate slides smoothly from up to down or down to up 

_Getter name:_ get_imageHeight()

_Setter name:_ set_imageHeight(value)



**imageTitleLabelID**

 ID of Label displaying the current picture's title 

_Getter name:_ get_imageTitleLabelID()

_Setter name:_ set_imageTitleLabelID(value)



**imageWidth**

 Width of the image container to animate slides smoothly from left to right or right to left 

_Getter name:_ get_imageWidth()

_Setter name:_ set_imageWidth(value)



**loop**

 Setting it to true will allow displaying pictures in cycle 

_Getter name:_ get_loop()

_Setter name:_ set_loop(value)



**nextButtonID**

 ID of the button that will allow you to see the next picture 

_Getter name:_ get_nextButtonID()

_Setter name:_ set_nextButtonID(value)



**playButtonID**

 ID of the button that will allow you to play/stop the slideshow 

_Getter name:_ get_playButtonID()

_Setter name:_ set_playButtonID(value)



**playButtonText**

 The text to be shown in the play button to play the slideshow 

_Getter name:_ get_playButtonText()

_Setter name:_ set_playButtonText(value)



**playInterval**

 An interval in milliseconds between slide transitions in play mode 

_Getter name:_ get_playInterval()

_Setter name:_ set_playInterval(value)



**previousButtonID**

 ID of the button that will allow you to see the previous picture 

_Getter name:_ get_previousButtonID()

_Setter name:_ set_previousButtonID(value)



**slideShowAnimationType**

 Type of animation used on changing one slide to another 

_Getter name:_ get_slideShowAnimationType()

_Setter name:_ set_slideShowAnimationType(value)



**slideShowServiceMethod**

 The webservice method that will be called to supply images 

_Getter name:_ get_slideShowServiceMethod()

_Setter name:_ set_slideShowServiceMethod(value)



**slideShowServicePath**

 The path to the webservice that the extender will pull the images from 

_Getter name:_ get_slideShowServicePath()

_Setter name:_ set_slideShowServicePath(value)



**stopButtonText**

 The text to be shown in the play button to stop the slideshow 

_Getter name:_ get_stopButtonText()

_Setter name:_ set_stopButtonText(value)



**useContextKey**

 Whether or not the ContextKey property should be used 

_Getter name:_ get_useContextKey()

_Setter name:_ set_useContextKey(value)



## Client methods

**controlsSetup()**

 Gets handles to various slideshow controls if specified 



**resetButtons()**

 Maintains various button states 



**resetSlideShowButtonState()**

 Maintains the play button state to reflect whether the slideshow is in play mode 



**setCurrentImage()**

 Maintains a slideshow current image 



**setCurrentSlide()**

 Maintains a slideshow current slide 



**setImage(value)**

 Sets a slideshow image 

_Params:_

* **value**
    * _Type:_ Slide
    * _Description:_ Image to set


**supportsAnimation(animationName)**

 Whether a slideshow supports a given animation name 

_Params:_

* **animationName**
    * _Type:_ String
    * _Description:_ Name of the animation


**updateImage(value)**

 Updates a slideshow current image 

_Params:_

* **value**
    * _Type:_ Slide
    * _Description:_ Image to update


## Client events

**slideChanged**

 Fires when a slide changes 

_Add event handler method:_ add_slideChanged(handler)

_Remove event handler method:_ remove_slideChanged(handler)

_Raise event method:_ raise_slideChanged()



**slideChanging**

 Fires when a slide begins to change 

_Add event handler method:_ add_slideChanging(handler)

_Remove event handler method:_ remove_slideChanging(handler)

_Raise event method:_ raise_slideChanging()
