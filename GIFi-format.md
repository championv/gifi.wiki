<img src="https://github.com/championv/gifi/blob/master/wiki_figures/format.png" align="middle" width="400" alt="Smiley face" align="middle">  
The GIFi binary consists of three parts, [GIF](https://github.com/championv/gifi/wiki/GIFi-format#gif), [sound circle schedules](https://github.com/championv/gifi/wiki/GIFi-format#sound-circle-schedules), and [sound circles](https://github.com/championv/gifi/wiki/GIFi-format#sound-circles).
### GIF
GIFi uses original GIF binary for reducing implementation complexities.
The GIF part consists of two fields, gif_len and gif_bin.  
<!-- GIF part image here -->
* gif_len: the length of the original GIF binary length in bytes.
* gif_bin: the original GIF binary.
  
### Sound circle schedules
GIFi schedules its sounds into [schdule-pieces](https://github.com/championv/wiki/Sound-circle#Scheduling) for synchronous sound playing. Each schedule-piece has its end-time and sound indices to play during the schedule-piece.  
<!-- sound circles schedules part here -->
* format: "Sound Schedule", which informs decoder the sound circle scheduling part starts. 
* version: "2015a", which informs decoder the sound circle scheduling method version.
* size: the number of schedule-pieces.
* schedule-piece
 * end-time: schedule-piece end-time
 * size: the number of sound indices which the schedule-piece contains.
 * indices: sound indices to be played during the schedule-piece
  
### Sound circles
GIFi expresses its sounds as sound-circles. Each [sound-circle](https://github.com/championv/gifi/wiki/Sound-circle) has radius, temporal circle positions, minimum volume, maximum volume, sound size, and original sound binary.
<!-- sound circles binary image here -->
* format: "GIFi-SoundCircle", which informs decoder that a sound-circle part starts.
* version: "2015a", which informs decoder the sound-circle binary format version.
* radius: circle radius.
* min_vol: minimum sound volume for the interactive sound effect.
* max_vol: maximum sound volume for the interactive sound effect.
* Temporal circle position
 * time: time when sound-circle locates on the x and y described below.
 * x: x coordinate of the sound-circle on image.
 * y: y coordinate of the sound-circle on image.
* sound_size: original sound binary size in bytes.
* sound: original sound binary.