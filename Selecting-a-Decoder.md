## Define the Decoder on the Server

First you need to define the codec or audio format that snapcast is using in __/etc/snapserver.conf__. 
Supported values are __flac, ogg, opus and pcm__. My recommendation would be to use opus!

```
codec = pcm
```
is selecting pcm the data will be provided as pcm. 

The default sample rate of 48000 is a bit high for pcm, so I suggest to adjust it as well e.g. with

```
sampleformat = 44100:16:2
```

## Define the Decoder for the Arduino Client

You need to install the necessary decoder library first! (See the urls below). 
Then you can use them in your __Arduino sketch__ as follows:

### PCM (WAV)

```C++
// codecs
WAVDecoder pcm;
// setup client
WiFiClient wifi;
I2SStream out;
SnapClient client(wifi, out, opus);
```
The WAVDecoder is part of the AudioTools.

### Opus

```C++
#include "AudioCodecs/CodecOpus.h"   // https://github.com/pschatzmann/arduino-libopus.git

// codecs
OpusAudioDecoder opus;
// setup client
WiFiClient wifi;
I2SStream out;
SnapClient client(wifi, out, opus);

```
You need to install [libopus](https://github.com/pschatzmann/arduino-libopus.git)

## Exerimental (not working yet)
### FLAC

```C++
#include "AudioCodecs/CodecFLAC.h"   // https://github.com/pschatzmann/arduino-libflac.git

// codecs
FLACDecoder flac;
// setup client
WiFiClient wifi;
I2SStream out;
SnapClient client(wifi, out, flac);

```
You need to install [libflac](https://github.com/pschatzmann/arduino-libflac.git)

### OGG (Vorbis)

```C++
#include "AudioCodecs/CodecVorbis.h" //https://github.com/pschatzmann/arduino-libvorbis-tremor

// codecs
VorbisDecoder ogg;
// setup client
WiFiClient wifi;
I2SStream out;
SnapClient client(wifi, out, ogg);

```
You need to install [libvorbis-tremor](https://github.com/pschatzmann/arduino-libvorbis-tremor.git). Currently it is only working with the low memory branch. 
