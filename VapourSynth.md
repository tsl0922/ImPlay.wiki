If libmpv is compiled with vapoursynth support, then ImPlay should support it.

**Example usage on Windows:**

1. [Install VapourSynth Portable](https://www.vapoursynth.com/doc/installation.html#windows-installation-portable)
2. Add VapourSynth install dir to the top of Windows PATH environment variable
3. Create `mpv.vpy` in ImPlay config dir (`Tools - Open Config Dir`):
  ```python
  from vapoursynth import core

  clip = video_in
  clip = core.std.FlipVertical(clip)
  clip.set_output()
  ```
4. Add mpv profile for VapourSynth (in `mpv.conf`):
  ```
  [VapourSynth]
  vf=vapoursynth="~~/mpv.vpy":buffered-frames=4:concurrent-frames=32
  profile-restore = copy
  ```
5. Activate the profile via `Tools - Profiles` menu

**Reference:**

- https://github.com/shinchiro/mpv-winbuild-cmake/wiki/Setup-vapoursynth-for-mpv
- https://github.com/mpvnet-player/mpv.net/wiki/Using-VapourSynth-in-mpv.net