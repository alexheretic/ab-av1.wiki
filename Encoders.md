# VAAPI
Hardware encoders named with suffix "_vaapi", see [ffmpeg docs](https://ffmpeg.org//ffmpeg-codecs.html#VAAPI-encoders).

To use also add `--enc-input vaapi_device=/dev/dri/renderD128 --enc-input hwaccel=vaapi --enc-input hwaccel_output_format=vaapi`.

E.g. 
```sh
ab-av1 crf-search -i test.mkv -e av1_vaapi --enc-input vaapi_device=/dev/dri/renderD128 --enc-input hwaccel=vaapi --enc-input hwaccel_output_format=vaapi 
```

