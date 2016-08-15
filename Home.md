


# Animation

 Animation is an abstract base class used as a starting point for all the other animations. It provides the basic mechanics for the animation (playing, pausing, stopping, timing, etc.) and leaves the actual animation to be done in the abstract methods getAnimatedValue and setValue. 



## Client properties

| Name | Description |
| --- | --- |
| [duration](#duration) |  Length of the animation in seconds. The default is 1\. <br> |
| [fps](#fps) |  Number of steps per second. The default is 25. <br> |
| [isActive](#isactive) |  true if animation is active, false if not. <br> |
| [isPlaying](#isplaying) |  true if animation is playing, false if not. <br> |
| [percentComplete](#percentcomplete) |  Percentage of the animation already played. <br> |
| [target](#target) |  Target Sys.UI.DomElement of the animation. <br> |


## Client methods

| Name | Description |
| --- | --- |
| [getAnimatedValue(percentage)](#getanimatedvaluepercentage) |  Determine the state of the animation after the given percentage of its duration has elapsed. <br> |
| [interpolate(start, end, percentage)](#interpolatestart-end-percentage) |  The interpolate function is used to find the appropriate value between starting and ending values given the current percentage. <br> |
| [onEnd()](#onend) |  The onEnd method is called just after the animation is played each time. <br> |
| [onStart()](#onstart) |  The onStart method is called just before the animation is played each time. <br> |
| [onStep(percentage)](#onsteppercentage) |  The onStep method is called repeatedly to progress the animation through each frame. <br> |
| [pause()](#pause) |  Pause the animation if it is playing. Calling play will resume where the animation left off. <br> |
| [play()](#play) |  Play the animation from the beginning or where it was left off when paused. <br> |
| [setOwner(owner)](#setownerowner) |  Makes this animation the child of another animation. <br> |
| [setValue(value)](#setvaluevalue) |  Set the current state of the animation. <br> |
| [stop()](#stop) |  Stop playing the animation. <br> |


## Client events

| Name | Description |
| --- | --- |
| [ended](#ended) |  Fires just after the animation is played each time. <br> |
| [started](#started) |  Fires just before the animation is played each time. <br> |
| [step](#step) |  Fires at each frame of the the animation. <br> |


## Client properties

### duration

 Length of the animation in seconds. The default is 1\. 

_Getter name:_ get_duration()<br>_Setter name:_ set_duration(value)

### fps

 Number of steps per second. The default is 25. 

_Getter name:_ get_fps()<br>_Setter name:_ set_fps(value)

### target

 Target Sys.UI.DomElement of the animation. 

_Getter name:_ get_target()<br>_Setter name:_ set_target(value)

### percentComplete

 Percentage of the animation already played. 

_Getter name:_ get_percentComplete()<br>_Setter name:_ set_percentComplete(value)

### isActive

 true if animation is active, false if not. 

_Getter name:_ get_isActive()

### isPlaying

 true if animation is playing, false if not. 

_Getter name:_ get_isPlaying()

## Client methods

### play()

 Play the animation from the beginning or where it was left off when paused. 

### pause()

 Pause the animation if it is playing. Calling play will resume where the animation left off. 

### stop()

 Stop playing the animation. 

### onStart()

 The onStart method is called just before the animation is played each time. 

### onStep(percentage)

 The onStep method is called repeatedly to progress the animation through each frame. 

_Params:_

* **percentage**
    * _Type:_ Number
    * _Description:_ Percentage of the animation already complete.


### onEnd()

 The onEnd method is called just after the animation is played each time. 

### getAnimatedValue(percentage)

 Determine the state of the animation after the given percentage of its duration has elapsed. 

_Params:_

* **percentage**
    * _Type:_ Number
    * _Description:_ Percentage of the animation already complete.


### setValue(value)

 Set the current state of the animation. 

_Params:_

* **value**
    * _Type:_ Object
    * _Description:_ Animation state.


### interpolate(start, end, percentage)

 The interpolate function is used to find the appropriate value between starting and ending values given the current percentage. 

_Params:_

* **start**
    * _Type:_ Number
    * _Description:_ Start of the range to interpolate.


* **end**
    * _Type:_ Number
    * _Description:_ End of the range to interpolate.


* **percentage**
    * _Type:_ Number
    * _Description:_ Percentage completed in the range to interpolate.


### setOwner(owner)

 Makes this animation the child of another animation. 

_Params:_

* **owner**
    * _Type:_ Object
    * _Description:_ Parent animation.


## Client events

### started

 Fires just before the animation is played each time. 

_Add event handler method:_ add_started(handler)<br>_Remove event handler method:_ remove_started(handler)<br>_Raise event method:_ raise_started()



### ended

 Fires just after the animation is played each time. 

_Add event handler method:_ add_ended(handler)<br>_Remove event handler method:_ remove_ended(handler)<br>_Raise event method:_ raise_ended()



### step

 Fires at each frame of the the animation. 

_Add event handler method:_ add_step(handler)<br>_Remove event handler method:_ remove_step(handler)<br>_Raise event method:_ raise_step()



# ParentAnimation (inherits [Animation](#animation))

 The ParentAnimation serves as a base class for all animations that contain children (such as Sys.Extended.UI.Animation.ParallelAnimation, Sys.Extended.UI.SequenceAnimation, etc.). It does not actually play the animations, so any classes that inherit from it must do so. Any animation that requires nested child animations must inherit from this class, although it will likely want to inherit off of Sys.Extended.UI.Animation.ParallelAnimation or Sys.Extended.UI.SequenceAnimation which will actually play their child animations. 



## Client properties

| Name | Description |
| --- | --- |
| [animations](#animations) |  Array of child animations to be played (there are no assumptions placed on order because it will matter for some derived animations like Sys.Extended.UI.Animation.SequenceAnimation, but not for others like Sys.Extended.UI.Animation.ParallelAnimation). To manipulate the child animations, use the functions add, clear, remove, and removeAt. <br> |


## Client methods

| Name | Description |
| --- | --- |
| [add(animation)](#addanimation) |  Add an animation as a child of this animation. <br> |
| [clear()](#clear) |  Clear the array of child animations. This will dispose the cleared child animations. <br> |
| [remove(animation)](#removeanimation) |  Remove the animation from the array of child animations. This will dispose the removed animation. <br> |
| [removeAt(index)](#removeatindex) |  Remove the animation at a given index from the array of child animations. <br> |


## Client properties

### animations

 Array of child animations to be played (there are no assumptions placed on order because it will matter for some derived animations like Sys.Extended.UI.Animation.SequenceAnimation, but not for others like Sys.Extended.UI.Animation.ParallelAnimation). To manipulate the child animations, use the functions add, clear, remove, and removeAt. 

_Getter name:_ get_target()

## Client methods

### add(animation)

 Add an animation as a child of this animation. 

_Params:_

* **animation**
    * _Type:_ Object
    * _Description:_ Child animation to add.


### remove(animation)

 Remove the animation from the array of child animations. This will dispose the removed animation. 

_Params:_

* **animation**
    * _Type:_ Object
    * _Description:_ Child animation to remove.


### removeAt(index)

 Remove the animation at a given index from the array of child animations. 

_Params:_

* **index**
    * _Type:_ Number
    * _Description:_ Index of the child animation to remove.


### clear()

 Clear the array of child animations. This will dispose the cleared child animations. 