GIFi renders its sound based on the interactions between users and sound circles.
Sound circle is a circle which represents the orbit of the sound.
If user's interactions like mouse pointer (in desktop) or touch (in smart-phone) are in the orbit of the sound, GIFi player plays the specific sound.
And sometimes mouse pointer can locates on the overlapping area of two or more sound circles.
In that case, the player mixes and plays all the specified sounds at the same time.
  
# Scheduling
Playing sound whenever the user mouse pointer in the orbit can make a side effect.
There are many types of sounds but most of them should be aware of the situation around the sound itself.
For example, there is a GIFi which shows a couple, a man saying "I love you.", and an woman saying "me, too.".
In this GIFi, the man's voice and woman's voice are represented as individual sound circles.
If the woman's voice plays whenever the mouse is on the woman's face, users can hear "me, too." ahead of "I love you".
To control these weird situations, GIFi supports pre-defined synchronous sound scheduling.
  
  
But sometimes asynchronous sounds are also needed.
A simple example is a reaction sound, which should react to user's action immediately.
So GIFi will support both types of sounds, but currently it only supports synchronous sounds.
  
### Synchronous sounds
Users can specify when a sound plays with gifi4j GIFi creator.
The schedule is encoded into a series of schedule pieces.
  
##### Schedule piece
The below image is an example of synchronous sounds.  
<!-- ![](https://github.com/championv/gifi/blob/master/wiki_figures/schedule_piece.png) -->
<img src="https://github.com/championv/gifi/blob/master/wiki_figures/schedule_piece.png" align="middle" width="400">
  
  
In the figure, sound A and sound B are scheduled.
A sound piece is generated whenever one of them starts or stops.
Each schedule piece is a \<key, value\> pair where the key is the end-time and the value is a set of name-tag of playable sounds.
For example, in the piece #3, its end-time is t3 and playable sound is sound B.
<!-- so that the number of playable sounds during the piece does not change. -->
  
# Animation
Sound circle can animate as time goes. GIFi stores a series of circle centroid in <key, value> form where the key is time in milli seconds and the value is a circle centroid at the time.
Since GIFi can not contain all the centroids at every time, it sparsely stores centroids and interpolates them in playing time.
Let's assume a sound circle has n centroids, \<t_1, (x_1, y_1)\>, \<t_2, (x_2, y_2)\>, ..., \<t_n, (x_n, y_n)\>, which are sorted in time ascending order.
Then the GIFi player linearly interpolates centroids for each time segment [t_i, t_(i+1)], where t_(n+1) is the GIF animation finishing time, as follows.    
  
<img src="https://github.com/championv/gifi/blob/master/wiki_figures/linear_interpolation.png" width="400" align="middle" >
<!--
![](https://github.com/championv/gifi/blob/master/wiki_figures/linear_interpolation.png)
x = x_1, \ for \ t\in [0, t_1]
y = y_1, \ for \ t\in [0, t_1]
x = \frac{x_{i+1}-x_i}{t_{i+1}-t_i} \times (t-t_i) + x_i, \ for \ t \in [t_i, t_{i+1}]
y = \frac{y_{i+1}-y_i}{t_{i+1}-t_i} \times (t-t_i) + y_i, \ for \ t \in [t_i, t_{i+1}]
-->  
  
# Interactions
<!--
In GIFi creation, users can season some interactive sound effects to the GIFi.
GIFi supports  uses mouse pointer position and touch actions to provide more interactive experiences.
### The alternative of mouse pointer hovering position for touch interface.
These days lots of web contents are consumed on the smart phone.
Unfortunately, there is no hovering mouse pointer position alternative for the touch interface.
So I decided to map mouse hovering position to the touch click position as temporary method.

One interest thing about this issue is the Samsung Galaxy Note's S-Pen.
It captures the hovering pen position so that it can partially resolve the problem.
-->
### Audiance Vector based sound effects
image depicting the audiance vector here.
The GIFi player calculates the audiance vector,
  
<img src="https://github.com/championv/gifi/blob/master/wiki_figures/v_audiance_mouse.png", width="500">  
<img src="https://github.com/championv/gifi/blob/master/wiki_figures/v_audiance_touch.png", width="500">  
  
Based on the vector, the GIFi can generate two kinds of sound effects as below.  

##### Distance based sound effects
The GIFi player calculates the distance,  
<img src="https://github.com/championv/gifi/blob/master/wiki_figures/d.png", width="150">  
, and makes use of it for linear volume and pitch control.
* Volume control  
<img src="https://github.com/championv/gifi/blob/master/wiki_figures/vol_control.png", width="500">
* Pitch control  
<img src="https://github.com/championv/gifi/blob/master/wiki_figures/pitch_control.png", width="500">
  
<!--
v_{audiance} = v_{mouse-position} - v_{circle-centroid}
v_{audiance} = v_{touch-position} - v_{circle-centroid}
d = \left | v_{audiance} \right |
vol = vol_{max} - vol_{min} \times d / r_{circle} + vol_{min}
pitch = pitch_{max} - pitch_{min} \times d / r_{circle} + pitch_{min}
-->
##### Direction based sound effects
The GIFi player calculates the disparity,  
<img src="https://github.com/championv/gifi/blob/master/wiki_figures/disparity.png", width="200">  
, and makes use of it for linear volume and pitch disparity control.  
* Volume control  
<img src="https://github.com/championv/gifi/blob/master/wiki_figures/disparity_vol.png", width="250">  
* Pitch control  
<img src="https://github.com/championv/gifi/blob/master/wiki_figures/disparity_pitch.png", width="250">  

<!--
d = v_{audiance}.x
vol_{left} = vol - d
vol_{right} = vol + d
pitch_{left} = pitch - d
pitch_{right} = pitch + d
-->
# Binary Format
The binary format for sound circles and their schedule is written in [GIFi format](https://github.com/championv/gifi/wiki/GIFi-format).