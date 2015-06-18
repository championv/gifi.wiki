image depicting GIFi file format here
GIFi file consists of three parts, [GIF](https://github.com/championv/wiki/GIFi-file-format#GIF), [sound circle schedules](https://github.com/championv/wiki/GIFi-file-format#Sound-circle-schedules), and [sound circles]((https://github.com/championv/wiki/GIFi-file-format#sound-circles).
### GIF
GIFi uses original GIF binary for the animation for reducing implementation complexities. The GIF part consists of two fields, gif_len and gif_bin.  
GIF part image here
* gif_len: the length of the original GIF binary length in bytes.
* gif_bin: the original GIF binary.
  
### Sound circle schedules
GIFi schedules its sounds into [schdule-picies](https://github.com/championv/wiki/Sound-circle#Scheduling) for synchronous sound playing. Each schedule-piece has its end-time and sound indices to play during the schedule-piece.  
sound circles schedules part here
* format: "Sound Schedule", which informs the method of sound circle scheduling. 
* version: "2015a", which informs the method version.
* size: the number of schedule-picies.
* schedule-piece
** end-time: schedule-piece end-time
** size: the number of sound indices which the schedule-piece contains.
** indices: sound indices to be played during the schedule-piece
  
### Sound circles
