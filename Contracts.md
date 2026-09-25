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

The meter places the picture with `albumart.pos` as `x,y` and `albumart.dimension` as `w,h`. Both are required. The picture is decoded by content and stretched to `w` by `h`, drawn over the screen picture and under the meter face. `albumart.mask` and `albumart.border` are not read.

## Process boundary

The Volumio plugin is the process that starts and stops the player binary. `plugin/` in the glass repo is the slot for that plugin. The binary it will start is `glass`.

Skins and fonts stay files. `SkinDesc` names them. `expose` opens the image files.

## Out of this contract

Peppy OS, the rescaler, and the legacy bookworm meter and spectrum plugins are not part of Glass.
