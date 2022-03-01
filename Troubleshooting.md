# Linux
## ffmpeg + VMAF issues
ab-av1 relies on having a recent ffmpeg compiled with libvmaf & having the VMAF models accessible. This can be tested with
```
ffmpeg -i vid.av1.mp4 -i vid.mp4 -lavfi libvmaf -f null -
```

If this doesn't work try
* Switching to [ffmpeg static](https://johnvansickle.com/ffmpeg/)
* Manually downloading [VMAF models](https://github.com/Netflix/vmaf/tree/master/model) to `/usr/local/share/model/`
  (at least models `vmaf_v0.6.1.json` & `vmaf_4k_v0.6.1.json`).