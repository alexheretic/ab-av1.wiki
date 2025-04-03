# VAAPI
Hardware encoders named with suffix "_vaapi", see [ffmpeg docs](https://ffmpeg.org//ffmpeg-codecs.html#VAAPI-encoders).

Args `--enc-input hwaccel=vaapi --enc-input hwaccel_output_format=vaapi` are provided by default since v0.9.4.

E.g. 
```sh
ab-av1 crf-search -i test.mkv -e hevc_vaapi 
```

