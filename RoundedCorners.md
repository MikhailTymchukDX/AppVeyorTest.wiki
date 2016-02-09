


# RoundedCornersExtender ([demo](http://ajaxcontroltoolkit.devexpress.com/RoundedCorners/RoundedCorners.aspx))

 The RoundedCorners extender applies rounded corners to existing elements. 



## Properties

| Name | Description |
| --- | --- |
| BorderColor |  Color of the border  |
| Color |  Background color of the rounded corner areas _**Remarks:**_ _By default, this property gets the background color of the panel that it is attached to_ |
| Corners |  The corners of the target panel that should be rounded _**Remarks:**_ _Possible values: \* None \* TopLeft \* TopRight \* BottomRight \* BottomLeft \* Top \* Right \* Bottom \* Left \* All_ |
| Radius |  Radius of the corners (and height of the added area). The default is 5  |


## Client properties

**borderColor**

 A string that contains the color of the border and therefore of the rounded corners 

_Getter name:_ get_borderColor()

_Setter name:_ set_borderColor(value)



**color**

 A string that contains the background color of the rounded corner areas 

_Getter name:_ get_color()

_Setter name:_ set_color(value)



**corners**

 A Sys.Extended.UI.BoxCorners object that specifies which corners should be rounded 

_Getter name:_ get_corners()

_Setter name:_ set_corners(value)



**radius**

 An integer value that specifies the radius of the corners (and the height of the added area). The default is 5 The default is 5 

_Getter name:_ get_radius()

_Setter name:_ set_radius(value)



## Client methods

**getBackgroundColor()**

 Returns the background color of the target element 



**isCornerSet(corner)**

 Checks whether a flag for this corner has been set 

_Params:_

* **corner**
    * _Type:_ Sys.Extended.UI.BoxCorners
    * _Description:_ Corner to check


**setCorner(corner, value)**

 Sets a corner as one that should be rounded 

_Params:_

* **corner**
    * _Type:_ Sys.Extended.UI.BoxCorners
    * _Description:_ Corner to set


* **value**
    * _Type:_ Boolean
    * _Description:_ True to set the value, false to clear it
