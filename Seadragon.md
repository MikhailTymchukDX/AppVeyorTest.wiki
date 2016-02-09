


# Seadragon ([demo](http://ajaxcontroltoolkit.devexpress.com/Seadragon/Seadragon.aspx))

 The SeaDragon control can be used for viewing images in an interactive manner. Use the mouse to pan and zoom around an image. 



## Properties

| Name | Description |
| --- | --- |
| AlwaysBlend |  Determines whether or not tiles should always blend in and out, not just when they're first loaded. Default is false  |
| AnimationTime |  The amount of time in seconds during which animations should last. Default is 1.5  |
| AutoHideControls |  Determines whether or not controls should be automatically hidden when the user mover the mouse away from the viewer and the image has stopped animating. Default is true  |
| BlendTime |  The amount of time in seconds when new tiles' blend changes from transparent to opaque. Default is 0.5  |
| clickDistThreshold |  The maximum number of pixels the mouse can move between a mousedown and mouseup for an action to be considered as a quick click. Default is 5  |
| ClickTimeThreshold |  The maximum number of milliseconds that can pass between a mousedown and mouseup for an action to be considered as a quick click. Default is 200  |
| Controls |  A collection of controls  |
| ControlsCollection |  A collection of SeaDragon controls  |
| ImageLoaderLimit |  The maximum number of concurrent image downloads that can be performed by each viewer. Default is 2  |
| ImmediateRender |  Determines whether or not the most appropriate tiles should always be rendered before any low-resolution tiles are rendered. The sharpening effect is lost, and instead a visible tiling effect occurs. Default is false  |
| MaxImageCacheCount |  Maximum number of cached images  |
| MaxZoomPixelRatio |  Maximum pixel ratio (screen pixel to content pixel) that can be obtained by zooming in. Default is 4  |
| MinPixelRatio |  Minimum pixel ratio  |
| MinZoomDimension |  Minimum size (in screen pixels) of any dimension that can be obtained by zooming out. Default is 16  |
| MouseNavEnabled |  Determines whether or not mouse navigation is enabled  |
| OnClientAnimation |  The name of a JavaScript function executed on animation on the client side  |
| OnClientAnimationEnd |  The name of a JavaScript function executed on the client side when animation ends  |
| OnClientAnimationStart |  The name of a JavaScript function executed on the client side when animation starts  |
| OnClientError |  The name of a JavaScript function executed on the client side when the error event occurs  |
| OnClientIgnore |  The name of a JavaScript function executed on the client side when the ignore event occurs  |
| OnClientOpen |  The name of a JavaScript function executed on the client side after an image is opened  |
| OnClientResize |  The name of a JavaScript function executed on the client side when an image is resized  |
| OverlaysCollection |  A collection of overlays  |
| ShowNavigationControl |  Determines whether or not navigation buttons should be shown  |
| SourceUrl |  A path for all UI images. It can be absolute or relative. If it is relative, it must be relative to an HTML page. This value change will affect only new viewers. Default is img  |
| SpringStiffness |  Determines how sharply springs used for animation move. Default is 5.0  |
| VisibilityRatio |  The minimum portion of the viewport that must show visible content in both dimensions. Default is 0.1  |
| WrapHorizontal |  Determines whether or not the control uses horizontal wrapping  |
| WrapVertical |  Determines whether or not the control uses vertical wrapping  |
| ZoomPerClick |  The factor by which images should zoom in on being clicked. Default is 2  |
| ZoomPerSecond |  The factor by which images should zoom in each second the zoom buttons are held down. Default is 2  |


# Viewer ([demo](http://ajaxcontroltoolkit.devexpress.com/Viewer/Viewer.aspx))





## Client properties

**alwaysBlend**

 Determines whether or not tiles should always blend in and out, not just when they're first loaded. Default is false 

_Getter name:_ get_alwaysBlend()

_Setter name:_ set_alwaysBlend(value)



**animationTime**

 The amount of time in seconds that animations should last. Default is \1\.5 

_Getter name:_ get_animationTime()

_Setter name:_ set_animationTime(value)



**autoHideControls**

 Determines whether or not controls should be automatically hidden when a user moves the mouse away from the viewer and the image has stopped animating. Default is true 

_Getter name:_ get_autoHideControl()

_Setter name:_ set_autoHideControl(value)



**blendTime**

 The amount of time in seconds that new tiles take to blend from transparent to opaque. Default is 0.5 

_Getter name:_ get_blendTime()

_Setter name:_ set_blendTime(value)



**clickDistThreshold**

 Maximum number of pixels the mouse can move between a mousedown and mouseup fo an action to be considered as a quick click. Default is 5 

_Getter name:_ get_clickDistThreshold()

_Setter name:_ set_clickDistThreshold(value)



**clickTimeThreshold**

 Maximum number of milliseconds that can pass between a mousedown and mouseup for an action to be considered as a quick click. Default is 200 

_Getter name:_ get_clickTimeThreshold()

_Setter name:_ set_clickTimeThreshold(value)



**controls**

 A list of controls 

_Getter name:_ get_controls()

_Setter name:_ set_controls(value)



**debugMode**

 Determines whether or not the debug mode is enabled 

_Getter name:_ get_debugMode()

_Setter name:_ set_debugMode(value)



**imageLoaderLimit**

 Maximum number of concurrent image downloads that can be performed by each viewer. Default is 2 

_Getter name:_ get_imageLoaderLimit()

_Setter name:_ set_imageLoaderLimit(value)



**immediateRender**

 Determines whether or not the most appropriate tiles should always be rendered before any low-resolution tiles are rendered. The sharpening effect is lost, and instead a visible tiling effect occurs. Default is false 

_Getter name:_ get_immediateRender()

_Setter name:_ set_immediateRender(value)



**maxImageCacheCount**

 Maximum number of cached images 

_Getter name:_ get_maxImageCacheCount()

_Setter name:_ set_maxImageCacheCount(value)



**maxZoomPixelRatio**

 Maximum pixel ratio (screen pixel to content pixel) that can be obtained from zooming in. Default is 4 

_Getter name:_ get_maxZoomPixelRation()

_Setter name:_ set_maxZoomPixelRation(value)



**minPixelRatio**

 Minimum pixel ratio 

_Getter name:_ get_minPixelRatio()

_Setter name:_ set_minPixelRatio(value)



**minZoomDimension**

 Minimum size (in screen pixels) of a dimension that can be obtained from zooming out. Default is 16 

_Getter name:_ get_minZoomDimension()

_Setter name:_ set_minZoomDimension(value)



**mouseNavEnabled**

 Determines whether or not mouse navigation is enabled 

_Getter name:_ get_mouseNavEnabled()

_Setter name:_ set_mouseNavEnabled(value)



**overlays**

 A list of overlay controls 

_Getter name:_ get_overlays()

_Setter name:_ set_overlays(value)



**prefixUrl**

 Prefix URL 

_Getter name:_ get_prefixUrl()

_Setter name:_ set_prefixUrl(value)



**showNavigationControl**

 Determines whether or not navigation buttons should be shown 

_Getter name:_ get_showNavigationControl()

_Setter name:_ set_showNavigationControl(value)



**springStiffness**

 Determines how sharply springs used for animations move. Default is 5.0 

_Getter name:_ get_springStiffness()

_Setter name:_ set_springStiffness(value)



**visibilityRatio**

 Minimum portion of the viewport that must show visible content in both dimensions. Default is 0.1 

_Getter name:_ get_visibilityRatio()

_Setter name:_ set_visibilityRatio(value)



**wrapHorizontal**

 Determines whether or not the control uses horizontal wrapping 

_Getter name:_ get_wrapHorizontal()

_Setter name:_ set_wrapHorizontal(value)



**wrapVertical**

 Determines whether or not the control uses vertical wrapping 

_Getter name:_ get_wrapVertical()

_Setter name:_ set_wrapVertical(value)



**xmlPath**

 An XML path 

_Getter name:_ get_xmlPath()

_Setter name:_ set_xmlPath(value)



**zoomPerClick**

 The factor by which images should zoom in on being clicked. Default is 2 

_Getter name:_ get_zoomPerClick()

_Setter name:_ set_zoomPerClick(value)



**zoomPerSecond**

 The factor by which images should zoom in each second the zoom buttons are held down. Default is 2 

_Getter name:_ get_zoomPerSecond()

_Setter name:_ set_zoomPerSecond(value)



## Client methods

**getNavControl()**

 Returns a navigation control of the viewer 



## Client events

**animationend**

 Fires when animation ends 

_Add event handler method:_ add_animationend(handler)

_Remove event handler method:_ remove_animationend(handler)



**animationstart**

 Fires when animation starts 

_Add event handler method:_ add_animationstart(handler)

_Remove event handler method:_ remove_animationstart(handler)



**error**

 Fires when the error occurs 

_Add event handler method:_ add_error(handler)

_Remove event handler method:_ remove_error(handler)



**ignore**

 Fires when the ignore event occurs 

_Add event handler method:_ add_ignore(handler)

_Remove event handler method:_ remove_ignore(handler)



**open**

 Fires when the viewer opens 

_Add event handler method:_ add_open(handler)

_Remove event handler method:_ remove_open(handler)



**resize**

 Fires on viewer resizing 

_Add event handler method:_ add_resize(handler)

_Remove event handler method:_ remove_resize(handler)



# Viewport ([demo](http://ajaxcontroltoolkit.devexpress.com/Viewport/Viewport.aspx))





## Client methods

**getAspectRatio()**

 Returns viewport aspect ratio 



**getBounds()**

 Returns viewport bounds 



**getCenter()**

 Returns viewport center point 



**getContainerSize()**

 Returns viewport container size 



**getZoom()**

 Returns viewport current zoom level 
