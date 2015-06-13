# How can GIFI represent a sound orbit?

# Data Structure


# Synchronization
### sound start
### sound end


# Animating sound circle
Sound circle can move on the time line. For supporting it, it stores circle centroids associated with the timeline. 
Before assigning the animating circle to the SC, the schedule has to be built up first.
At the timing of the first sound starting, there has to be a first circle.
The time unit of the sound circle animation is 100 ms.

The SC animation is represented in a radius and 2-D points with timing.
The user can mark the location of the SC in the every 100 ms.
But even if the SC has very sparse circles, GIFI decoder linearly interpolate it.
Let's have an example with a SC whose parameters are as below.
* sound playing time: 1300 ms
schedule
playing time 1300 mschedule is  ~~~~ 400~ radius is 100px and circle centroids are <1300, 

Every sound has to have a circle.



# Interactions
### Distance based sound effects
* Volume control
* Pitch control

# Sound Circle generation

# Visualization

# Binary Format