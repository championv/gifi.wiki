# What is the GIFi?
Whenever I see a gif, I feel something is missing.  
That is the SOUND.  
That missing motivated me to blend the sound with gif.  
And I believe if I season it with some interactions, it would be wonderful.  
GIFi is the more interactive GIF supporting such sounds and interactions.

# Analysis of GIF and others
The currently used GIF versions is 89a, which means the last update was done in 1989.
Even if it is a super grandfather in computer tech area, it is surprisingly still alive.
The secret key of its longevity is its own user experience.
A GIF image contains a couple of image frames which compose a short animation.
The animation repeats infinitely, and it is not required to be high resolution and contain many frames.
Its short repeating animation gives a kind of rhythmical feeling.
Its lightness makes it more portable and users easy to consume.

These unique experiences are cool but the computer technologies grew up too much for 25 years.
Also other image formats are born very long time ago, although some of them have recent updates.
Finally, I recognized that most of the contemporary image formats do not take account of the mobile computing environment.  
<!-- // image formats birth year and lated version year table here  
// image formats / birth year / lated update date  -->
<!--
# Next generation image format
I believe we can find some clues for the next generation image format from GIF case.
First, we need to draw a line between the image and video.
Their main difference is the audio, but I believe the more important feature for us to consider is playing time.
GIF contains many images but 

Video is a series of images with audio.
Then GIF can be a video if it contains audio?
I believe that although GIF include audio in itself, it would still be an image rather than video.


image should contain animation
image vs video
image vs audio (e.g., samsung sound shot)
video vs audio
-->
<!-- 
Then what should image file formats include for receiving the mobile computing era?
First, images should be dynamic.  
Generally speaking, the dynamic image is called video.
But the dynamic image I mean is the video can be played without the serious video player.
Since common video has a lot of frames per second and long playing time (usually more than 10 seconds), they need special playing back techniques and cause delays before and during playing.
And it disturbs user's ears when users are not interested in that video anymore.
In this case users have to explicitly stop the video as they done to start the video.
Moreover, smart phones have their own video player and its video playing UI disturbs user's flexible web browsing by requiring more touches.
I believe that these problems of current videos and video players on the web increases the value of GIF.  

here, two ways
develope image formats
develope video formats and players.

Second, images should open their mind.  
That is images should do their endeavor to receive and understand viewer's intention and interactions.
-->
  
<!--
# Related works
RIA(Rich Internet Application) plug-in(Adobe flash, flex, shockwave, javascript based flash by Firefox, MS silverlight, JavaFX, Apple quicktime): heavy, javascript is including more features of them day by day, e.g., web based video player was on flash but these day they are based on HTML5.
gif with sound
video with interaction(Youtube)
-->
  
# Goal of GIFi
### Problem statement
I believe to provide fruitful mobile experience, image should take account for user experiences using features like animations, sounds and interactions.
The goal of GIFi is to support such features by expanding the GIF file format.
<!-- why gif?
why sound?
why interactions? -->
  
### Constraints
  
### Approach
GIFi expresses sounds as circles called, [Sound Circle](https://github.com/championv/gifi/wiki/Sound-Circle). Sound circles enable GIFi to be audible and interactive. 
To support the new file format, I implemented four tools, creator, encoder, decoder, and player.
[gifi4j](https://github.com/championv/gifi/wiki/gifi4j) implements all four tools in Java.
[gifi4js](https://github.com/championv/gifi/wiki/gifi4js) implements decoder and player in Javascript.

* creator: [GIFi creator](https://github.com/championv/gifi/wiki/gifi4j#creator) helps user to blend sounds and interactions to existing GIF.
* encoder: [GIFi encoder](https://github.com/championv/gifi/wiki/gifi4j#encoder) encodes sound schedules and sound circles created by the user into [GIFi binary](https://github.com/championv/gifi/wiki/GIFi-format).
* decoder: [GIFi encoder](https://github.com/championv/gifi/wiki/gifi4j#decoder) translates GIFi binary and restores the GIFi instance.
* player: [GIFi player](https://github.com/championv/gifi/wiki/gifi4j#player) plays GIFi.
  

# Contributions
GIFi is the first image which seamlessly includes audio. (vs. samsung sound shot)
world first file format supporting interactivity
Its javascript version decoder can run on almost any web browsers.
So I can say gifi would be the world first file format which supports the user interaction without any "serious" and "heavy" machines like flash player, java VM, and so on.

# Future work
high resolution image
more sound circles
visual reaction?

