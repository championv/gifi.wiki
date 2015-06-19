GIFi renders its sound based on the interactions between users and sound circles.
Sound circle is a circle which represents the orbit of the sound.
If user's interactions like mouse pointer (in desktop) or touch (in smart-phone) are in the orbit of the sound, GIFi player plays the specific sound.
And sometimes mouse pointer can locates on the overlapping area of two or many sound circles.
In that case, the player mixes and plays all the sounds at the same time.
  
# Scheduling
Playing sound whenever the user mouse pointer in the orbit can make a side effect.
There are many types of sounds but most of them should be aware of the situation around the sound itself.
For example, there is a GIFi which shows a couple, a man saying "I love you.", and a woman saying "me, too.".
In this GIFi, the man's voice and woman's voice are represented as individual sound circles.
If the woman's voice plays whenever the mouse is on the woman's face, users can hear "me, too." ahead of "I love you".
To control these weird situations, GIFi supports pre-defined synchronous sound scheduling.
But sometimes asynchronous sounds are also needed.
A simple examples is reaction sound, which should react to user's action immediately.
So GIFi will support both types of sounds, but currently it only supports synchronous sounds.
  
### Synchronous sounds
The GIFi creator can specify when a sound plays with gifi4j GIFi creator.
The schedule is encoded into a series of schedule pieces.
  
##### Schedule piece
The below image is an example of synchronous sounds.  
![](https://github.com/championv/gifi/blob/master/wiki_figures/schedule_piece.png)
In the figure, sound A and sound B are scheduled.
A sound piece is generated when one of them starts or stops so that the number of playable sounds during the piece does not change.
Each schedule piece consists of its end-time and name-tag of playable sounds.
For example, in the piece #3, its end-time is t3 and playable sound is sound B.
  
# Animation
Sound circle can animate as time goes. GIFi stores a series of circle centroid in <key, value> form where the key is time in milli seconds and the value is a circle centroid at the time.
Since GIFi can not contain all the centroids at every time, it sparsely stores centroids and interpolates them in playing time.
Let's assume a sound circle has n centroids, \<t_1, (x_1, y_1)\>, \<t_2, (x_2, y_2)\>, ..., \<t_n, (x_n, y_n)\>, which are sorted in time ascending order.
Then the GIFi player linearly interpolates centroids for each time segment [t_i, t_(i+1)], where t_(n+1) is the GIF animation finishing time, as follows.    
![equation](http://www.sciweavers.org/tex2img.php?eq=1%2Bsin%28mc%5E2%29%0D%0A&bc=White&fc=Black&im=jpg&fs=12&ff=arev&edit=0)
x = (x_(i+1)-x_i) / (t_(i+1)-t_i) \* (t-t_i) + x_i, for all t in [t_i, t_(i+1)]  
y = (y_(i+1)-y_i) / (t_(i+1)-t_i) \* (t-t_i) + y_i, for all t in [t_i, t_(i+1)]  
  
For example, an user specifies circle centroids as <400, (233, 432)>, <1200, (544, 555)>, <3700, (440, 220)>.
Then GIFi player linearly interpolates centroids for each time segments, [0, 400], [400, 1200], [1200, 3700], and [3700, 
But user specified circle positions are sparse so that the GIFi player needs to interpolate it.


Before assigning the animating circle to the SC, the schedule has to be built up first.
At the timing of the first sound starting, there has to be a first circle.
The time unit of the sound circle animation is 100 ms.

The SC animation is represented in a radius and 2-D points with timing.
The user can mark the location of the SC in the every 100 ms.
But even if the SC has very sparse circles, GIFI decoder linearly interpolate it.
Let's assume a SC has n centroids, <t_1, (x_1, y_1)>, <t_2, (x_2, y_2)>, ..., <t_n, (x_n, y_n)>, which are sorted in time ascending order.
Then the decoder generate the linear moving model,  
  
x = (x_(i+1)-x_i) / (t_(i+1)-t_i) * (t-t_i) + x_i, for all t in [t_i, t_(i+1)]  
y = (y_(i+1)-y_i) / (t_(i+1)-t_i) * (t-t_i) + y_i, for all t in [t_i, t_(i+1)]  
  
Let's have an example of animating SC with a SC whose parameters are as below.
* sound playing time: 1300 ms
* schedule: 400 ms ~ 1699 ms, 3100 ms ~ 4399 ms
* radius: 100 px
* centroids: <400, (233, 432)>, <1200, (544, 555)>, <3700, (440, 220)>  
  
The example SC has three centroids.
The first centroid at the initial sound starting time is mendatory for all SCs.
If the number of centroids is more than two, the SC animates according to the specified time.
In the example, the second centroid is at time 1200 ms.
The decoder genrates the linear animating model for each axis as below.  
x = (544-233) / (1200-400) * t + 233, for t in [400, 1200]  
x = (440-544) / (3700-1200) * t + 544, for t in [1200, 3700]  
y = (555-432) / (1200-400) * t + 432, for t in [400, 1200]  
y = (220-555) / (3700-1200) * t + 555, for t in [1200, 3700]  

Every sound has to have a circle.



# Interactions
In GIFi creation, users can season some interactive sound effects to the GIFi.
GIFi supports 
SC uses mouse pointer position and touch actions to provide more interactive experiences.
### The alternative of mouse pointer hovering position for touch interface.
These days lots of web contents are consumed on the smart phone.
Unfortunately, there is no hovering mouse pointer position alternative for the touch interface.
So I decided to map mouse hovering position to the touch click position as temporary method.
  
One interest thing about this issue is the Samsung Galaxy Note's S-Pen.
It captures the hovering pen position so that it can partially resolve the problem.
  
### Audiance Vector based sound effects
image depicting the audiance vector here.
SC palyer calculates the audiance vector,  
v_audiance = v_mouse_position - v_sound_circle_center  
or  
v_audiance = v_touch_position - v_sound_circle_center    
Based on the vector, it generates two kinds of sound effects as below.  

###### Distance based sound effects
SC player calculates the distance,
distance = |v_audiance|  
, and makes use of it for linear volume and pitch control.
* Volume control  
volume = (max_volume-min_volume) * distance/sound_circle_radius + min_volume  
* Pitch control  
pitch = (max_pitch-min_pitch) * distance/sound_circle_radius + min_pitch  
  
###### Direction based sound effects
SC player calculates the disparity,
disparity = v_audiance.x  
, and makes use of it for linear volume and pitch disparity control.
* Volume control  
left_volume = volume - disparity  
right_volume = volume + disparity 
* Pitch control  
left_pitch = pitch - disparity  
right_pitch = pitch + disparity   


# Binary Format
The binary format for sound circles and their schedule is written in [GIFi format](https://github.com/championv/wiki/GIFi format).