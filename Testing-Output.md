I am using __ffmpeg__ to test the functionality:

In order to prevent the following error: __/tmp/snapfifo: Permission denied__, I executed the following command
```
sudo sysctl fs.protected_fifos=0
```
And then I can start to play audio e.g. from a url with 

```
ffmpeg -i http://stream.srg-ssr.ch/m/rsj/mp3_128 -f s16le -c:a pcm_s16le  /tmp/snapfifo
```
Stop the local snapclient
```
service snapclient stop
```
Edit snapserver
```
sudo nano /etc/snapserver.conf
```
I recommend to use opus
```
# Default sample format
sampleformat = 48000:16:2

# Default transport codec
# (flac|ogg|opus|pcm)[:options]
# Type codec:? to get codec specific options
codec = opus
```

