### How to turn off ImPlay logo?

add `force-window` and `idle=yes` to your `mpv.conf`.

### How do you make OSC like screenshots on README?

install [mpv-osc-modern](https://github.com/maoiscat/mpv-osc-modern) and [thumbfast](https://github.com/po5/thumbfast).
> **NOTE:** you need to change `thumbfast.lua` to make it work, find `local mpv_path = "mpv"` and change it to `local mpv_path = "ImPlay"`.

### How to display non-English characters on interface?

select a Glyph Ranges for your language in `Help-Settings-Font`, you may want to select a custom font if you don't like the embeded one.