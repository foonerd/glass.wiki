# Contracts

Glass reads these. It does not rename them in the first cut. A change here is its own migration.

## Meter FIFO

| | |
| --- | --- |
| Path | `/tmp/myfifo` |
| Record | 4 bytes |
| Layout | Left `u16` little-endian, then right `u16` little-endian |
| Reader rule | Drain the pipe and keep the latest record |

## Spectrum FIFO

| | |
| --- | --- |
| Path | `/tmp/myfifosa` |
| Record | `4 × bin_count` bytes |
| Layout | One `i32` little-endian per bin, in order |
| Writer | The ALSA scope writes one bin per `write` |
| Reader rule | Drain the pipe and keep the latest whole record |

`bin_count` defaults to 20, matching the Volumio ALSA template. A bin equal to `spectrum_max` (100) is a full bar. `plot` turns the raw values into fractions.

## Frame rate

`[current] frame.rate` in the plugin `config.txt`. The UI allows 10 through 60. Missing file or key is 30. The player sleeps `1 / frame.rate` between steps.

## Theme size

`meter.folder` is `WIDTHxHEIGHT` plus optional text. That is the frame size. `screen.width` and `screen.height` override it when both are set. The background file is `bgr.filename` in `meters.txt`, or `screen.bgr` when the meter sets one. `random` and `list` use the first meter in the file. The picture is copied at its own size and is not scaled.

## Theme text

Fonts come from `[current]` in the plugin `config.txt`: `font.path` joined with `font.light`, `font.regular` and `font.bold`. The clock font is `font.digi` when set, otherwise `DSEG7Classic-Italic.ttf` in the `fonts` directory beside the player's handlers.

Each meter in `meters.txt` places its texts. A position is `x,y` or `x,y,style`; the top of the em box sits at `y`.

| Key | Text | Default style |
| --- | --- | --- |
| `playinfo.title.pos` | Title | `bold` |
| `playinfo.artist.pos` | Artist, or `Artist - Album` when the meter has no album line | `light` |
| `playinfo.album.pos` | Album on its own line | `light` |
| `playinfo.samplerate.pos` | `samplerate bitdepth` as the player reports them | `light` |
| `time.remaining.pos` | `mm:ss` left in the track, red in the last ten seconds, absent when the source has no length | `digi` |

Colours are `playinfo.title.color`, `playinfo.artist.color`, `playinfo.album.color`, `playinfo.samplerate.color` and `time.remaining.color`, falling back to `font.color`, then white. Sizes are `font.size.light`, `font.size.regular`, `font.size.bold` and `font.size.digi`, with the player's defaults 30, 35, 40 and 40. `playinfo.maxwidth` clips the title, artist and album lines. Text does not scroll.

## Album art

The player reports the art location in its state. A location that starts with `/` is a path the player serves on `localhost:3000`; anything else is fetched as given. The answer must carry an image content type. `intake` fetches in the background with a three second limit and keeps the bytes under the temp directory, keyed by the location; a picture fetched earlier for the same location is reused.

The meter places the picture with `albumart.pos` as `x,y` and `albumart.dimension` as `w,h`. Both are required. The picture is decoded by content and stretched to `w` by `h`, drawn over the screen picture and under the meter face. `albumart.mask` names a picture in the theme folder; it is stretched to the box and its white is cut away, its black kept. `albumart.border` is a width in pixels drawn inside the box in `font.color`.

## Type area

`playinfo.type.pos` places the area. `playinfo.type.dimension` is its box; `1,1`, zero or absent means no box, which only text mode accepts. `playinfo.type.mode` is `icon`, `text` or `both`; the meter's value wins over the player's `[current]` value, and the default is `icon`. `playinfo.type.align` is `left`, `center` or `right` inside a box, default `center`. `playinfo.type.color` colours the label and tints an SVG icon, and defaults to `font.color`. `playinfo.type.fontsize` sets the label size; absent, it is the samplerate size, or inside a box the smaller of that and `0.45 × height`, at least 10. The label uses the samplerate font style.

The key is the reported track type in lower case with spaces as underscores, `dsf` as `dsd`, cut at the first character outside `a-z`, `0-9` and `_`, then the aliases the player uses (`webradio` is `radio`, `tidal_connect` is `tidal`, and so on). The icon is `format-icons/<key>.png` then `.svg` in the theme folder, then `<key>.svg` beside the player's handlers, then Volumio's stock set, matched ignoring case. An SVG is rendered with resvg fitted inside the box and tinted with the type colour; a PNG keeps its colours. Without an icon the label is drawn: proper case for known services, upper case otherwise. In `both` mode the icon sits on the left in a square of the box's shorter side and the label three pixels to its right.

## Process boundary

The Volumio plugin is the process that starts and stops the player binary. `plugin/` in the glass repo is the slot for that plugin. The binary it will start is `glass`.

Skins and fonts stay files. `SkinDesc` names them. `expose` opens the image files.

## Out of this contract

Peppy OS, the rescaler, and the legacy bookworm meter and spectrum plugins are not part of Glass.
