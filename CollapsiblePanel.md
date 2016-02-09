


# CollapsiblePanelExtender ([demo](http://ajaxcontroltoolkit.devexpress.com/CollapsiblePanel/CollapsiblePanel.aspx))

 An extender class which adds collapse/expand behavior to an ASP.NET Panel control. The panel that is extended can then be collapsed or expanded by the user of the page, which is handy for doing things like showing or hiding content or maximizing available space. 



## Properties

| Name | Description |
| --- | --- |
| AutoCollapse |  If true, and the panel is in its 'expanded' state, the panel will automatically collapse when the mouse pointer moves off of the panel. The default is false  |
| AutoExpand |  If true, and the panel is in its 'collapsed' state, the panel will automatically expand when the mouse pointer moves into the panel. The default is false  |
| CollapseControlID |  The server ID of the control to initiate the collapse of the target panel. The panel will collapse when this control fires its client side "onclick" event _**Remarks:**_ _If this value is the same as the value for "ExpandControlID", the CollapsiblePanel will toggle when this control is clicked_ |
| Collapsed |  Signals the initial collapsed state of the control. Note this will not cause an expanded control to collapse at initialization, but rather tells the extender what the initial state of the Panel control is. The default is false  |
| CollapsedImage |  Image to be displayed when the Panel is collapsed and the ImageControlID is set  |
| CollapsedSize |  The size of the panel when it is in it's collapsed state. To avoid flicker when your page initializes, set the initial height (or width) of your Panel control to match this value, and set the Collapsed property to 'true' _**Remarks:**_ _The default value is -1, which indicates that the CollapsiblePanel should initialize the CollapsedSize based on the initial size of the object_ |
| CollapsedText |  The text to display in the collapsed state. When the panel is collapsed, the internal contents (anything between the start and ending tags) of the control referenced by the TextLabelID property will be replaced with this text. This collapsed text is also used as the alternate text of the image if ImageControlID is set  |
| ExpandControlID |  The server ID of the control to initiate the expansion of the target panel. The panel will opening when this control fires its client side "onclick" event _**Remarks:**_ _If this value is the same as the value for "CollapseControlID", the CollapsiblePanel will toggle when this control is clicked_ |
| ExpandDirection |  The dimension to use for collapsing and expanding - vertical or horizontal  |
| ExpandedImage |  Image to be displayed when the Panel is expanded and the ImageControlID is set  |
| ExpandedSize |  The size of the panel when it is in it's opened state. To avoid flicker when your page initializes, set the initial width of your Panel control to match this value, and set the Collapsed property to 'false' _**Remarks:**_ _The default value is -1, which indicates that the CollapsiblePanel should initialize the ExpandedSize based on the parent div offsetheight if aligned vertically and parentdiv offsetwidth if aligned horizonatally_ |
| ExpandedText |  The text to display in the expanded state. When the panel is expanded, the internal contents (anything between the start and ending tags) of the control referenced by the TextLabelID property will be replaced with this text. This expanded text is also used as the alternate text of the image if ImageControlID is set  |
| ImageControlID |  The ID of an image control to display the current state of the Panel. When the collapsed state of the panel changes, the image source will be changed from the ExpandedImage to the CollapsedImage. We also use the ExpandedText and CollapsedText as the image's alternate text if they are provided  |
| ScrollContents |  Determines whether the contents of the panel should be scrolled or clipped if they do not fit into the expanded size. The default is false  |
| SuppressPostBack |  Determines whether the CollapsiblePanelBehavior should suppress the click operations of the controls referenced in CollapseControlID and/or ExpandControlID. _**Remarks:**_ _By default, this value is false, except for anchor ("A") tags_ |
| TextLabelID |  The ID of a label control to display the current state of the Panel. When the collapsed state of the panel changes, the entire HTML contents (anything between the start and ending tags of the label) will be replaced with the status text  |


## Client properties

**autoCollapse**

 Whether to automatically collapse the target when the mouse is moved off of it 

_Getter name:_ get_autoCollapse()

_Setter name:_ set_autoCollapse(value)



**autoExpand**

 Whether to automatically expand the target when the mouse is moved over it 

_Getter name:_ get_autoExpand()

_Setter name:_ set_autoExpand(value)



**collapseControlID**

 ID of the control used to collapse the target when clicked 

_Getter name:_ get_collapseControlID()

_Setter name:_ set_collapseControlID(value)



**collapsed**

 Whether or not the panel is collapsed 

_Getter name:_ get_collapsed()

_Setter name:_ set_collapsed(value)



**collapsedImage**

 Path to an image to show in the element specified by ImageControlID when the target is collapsed 

_Getter name:_ get_collapsedImage()

_Setter name:_ set_collapsedImage(value)



**collapsedSize**

 The size of the target, in pixels, when it is in the collapsed state 

_Getter name:_ get_collapsedSize()

_Setter name:_ set_collapsedSize(value)



**collapsedText**

 Text to show in the element specified by TextLabelID when the target is collapsed. This text is also used as the alternate text of the image if ImageControlID has been provided 

_Getter name:_ get_collapsedText()

_Setter name:_ set_collapsedText(value)



**expandControlID**

 ID of the control used to expand the target when clicked 

_Getter name:_ get_expandControlID()

_Setter name:_ set_expandControlID(value)



**expandDirection**

 Direction the panel will expand and collapse (can be either "Vertical" or "Horizontal") 

_Getter name:_ get_expandDirection()

_Setter name:_ set_expandDirection(value)



**expandedImage**

 Path to an image to show in the element specified by ImageControlID when the target is expanded 

_Getter name:_ get_expandedImage()

_Setter name:_ set_expandedImage(value)



**expandedSize**

 The size of the target, in pixels, when it is in the expanded state 

_Getter name:_ get_expandedSize()

_Setter name:_ set_expandedSize(value)



**expandedText**

 Text to show in the element specified by TextLabelID when the target is expanded. This text is also used as the alternate text of the image if ImageControlID has been provided 

_Getter name:_ get_expandedText()

_Setter name:_ set_expandedText(value)



**imageControlID**

 ID of the <img> element where an icon indicating the collapsed status of the target will be placed 

_Getter name:_ get_imageControlID()

_Setter name:_ set_imageControlID(value)



**scrollContents**

 Whether to add a scrollbar when the contents are larger than the target (the contents will be clipped if false) 

_Getter name:_ get_scrollContents()

_Setter name:_ set_scrollContents(value)



**suppressPostBack**

 Whether or not to suppress postbacks generated when the CollapseControlID or ExpandControlID elements are clicked 

_Getter name:_ get_suppressPostBack()

_Setter name:_ set_suppressPostBack(value)



**targetHeight**

 Wrap the height of the panel 

_Getter name:_ get_targetHeight()

_Setter name:_ set_targetHeight(value)



**targetWidth**

 Wrap the width of the panel 

_Getter name:_ get_targetWidth()

_Setter name:_ set_targetWidth(value)



**textLabelID**

 ID of the element where the "status text" for the target will be placed 

_Getter name:_ get_textLabelID()

_Setter name:_ set_textLabelID(value)



## Client methods

**collapsePanel(eventObj)**

 Collapse the panel. Public function that users should call if they wish to operate the collapsible panel programmatically 

_Params:_

* **eventObj**
    * _Type:_ Object
    * _Description:_ Event info


**expandPanel(eventObj)**

 Open the panel. Public function that users should call if they wish to operate the collapsible panel programmatically 

_Params:_

* **eventObj**
    * _Type:_ Object
    * _Description:_ Event info


**togglePanel(eventObj)**

 Event handler to expand or collapse the panel (based on its current state) This is the public function that should be called instead of \_toggle if you wish to programmatically open and close the collapsible panel 

_Params:_

* **eventObj**
    * _Type:_ Object
    * _Description:_ Event info


## Client events

**collapseComplete**

 Fires when collapse completes 

_Add event handler method:_ add_collapseComplete(handler)

_Remove event handler method:_ remove_collapseComplete(handler)

_Raise event method:_ raise_collapseComplete()



**collapsed**

 Fires when control is collapsed 

_Add event handler method:_ add_collapsed(handler)

_Remove event handler method:_ remove_collapsed(handler)

_Raise event method:_ raise_collapsed()



**collapsing**

 Fires when control is collapsing 

_Add event handler method:_ add_collapsing(handler)

_Remove event handler method:_ remove_collapsing(handler)

_Raise event method:_ raise_collapsing()



**expandComplete**

 Fires when expand completes 

_Add event handler method:_ add_expandComplete(handler)

_Remove event handler method:_ remove_expandComplete(handler)

_Raise event method:_ raise_expandComplete()



**expanded**

 Fires when control is expanded 

_Add event handler method:_ add_expanded(handler)

_Remove event handler method:_ remove_expanded(handler)

_Raise event method:_ raise_expanded()



**expanding**

 Fires when control is expanding 

_Add event handler method:_ add_expanding(handler)

_Remove event handler method:_ remove_expanding(handler)

_Raise event method:_ raise_expanding()
