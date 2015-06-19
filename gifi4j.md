It contains four Java-based tools for GIFi creation, encoding, decoding, and playing.

# Creator
gifi4j creator enables users to add sounds and interactions into the existing GIF.
<img src="https://github.com/championv/gifi/blob/master/wiki_figures/gifi4j_creator.png" width="600">  
Users can load a GIF by "open GIF" button and sounds by "open Sound" button.
  
#### Sound circle generation
"Set Sound Circle" buttons of Sound Panel enables an user can draw a circle of specific sound by dragging mouse on Animation Panel.
To make the circle animate, the user can select and drag the circle after choosing the timing on the time slider of Animation Panel.  
  
#### Sound circle scheduling
Users can define the [synchronous schedule](https://github.com/championv/gifi/wiki/Sound-Circle#synchronous-sounds) of sounds using time slider of Sound Panel.
In the panel, each sound has its own time slider, and the user can decide sound appearing time on it.
  
# Encoder
If the user press the "Render" button, the encoder encodes the info on the gifi4j creator, and generates a GIFi file.
You can find the encoder codes in [com.jongseok.gifi.Gifi.java](https://github.com/championv/gifi/blob/master/gifi4j/src/com/jongseok/gifi/Gifi.java).

# Decoder
It restores the Java GIFi instance from the GIFi file.
You can find the decoder codes in [com.jongseok.gifi.decoder.GifiDecoder.java](https://github.com/championv/gifi/blob/master/gifi4j/src/com/jongseok/gifi/decoder/GifiDecoder.java).

# Player
It is not fully implemented yet. It would be updated.