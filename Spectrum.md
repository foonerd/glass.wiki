# Spectrum

A theme can show a spectrum analyser beside or instead of its meters. The meter section in `meters.txt` places the spectrum box; the spectrum's own look, bars, colours and reflection, comes from the spectrum theme of the same name under the spectrum templates tree.

<p align="center"><img src="images/theme-spectrum.png" width="640" alt="A meter theme with a spectrum"></p>

## Placing the spectrum in a meter

```ini
[black-white-spectrum]
config.extend = True
spectrum.visible = True
spectrum.name = black-white
spectrum.size = 400,200
spectrum.pos = 100,300
```

| Key | Meaning |
| --- | --- |
| `spectrum.visible` | `True` shows the spectrum, `False` or absent hides it. |
| `spectrum.name` | The section of the spectrum theme to draw. Absent, the meter's own section name is used. |
| `spectrum.size` | Width and height of the box in pixels. |
| `spectrum.pos` | Top left of the box on screen. |

Everything the spectrum draws is clipped to its box. The box sits at the meter layer of the drawing order: above the background and any background artwork, below album art, reels, the tonearm, texts and the foreground picture.

## The spectrum theme

Spectrum themes live beside the meter themes, in a folder of the same name under `templates_spectrum`; a theme zip from the [[Catalog]] carries both when the theme has a spectrum. Each `[section]` of the spectrum theme's `spectrum.txt` describes one look:

```ini
[black-white]
spectrum.x = 0
spectrum.y = 0
size = 60
bar.type = color
bar.color = 220,220,220
bar.width = 12
bar.height = 200
bar.gap = 3
topping.height = 3
topping.step = 2
reflection.type = gradient
reflection.gradient = 60,60,60,10,10,10
reflection.gap = 4
bgr.type = color
bgr.color = 0,0,0
```

| Key | Meaning |
| --- | --- |
| `spectrum.x`, `spectrum.y` | Where the bars start inside the box. |
| `size` | The number of bars. The bank's bands are regrouped into that many bars on the previous engine's logarithmic frequency scale. |
| `bins`, `channels`, `scale`, `window` | What the tap measures for this spectrum: the bands (1 to 256, over 20 Hz to 20 kHz), the channels (1 for the two channels' average, 2 for each), the scale (`log`, `mel` or `linear`) and the FFT window (2048 to 16384 samples). A section that names none is measured at `size` rounded up to 32, 64, 128 or 256 on the log scale. The player measures one bank for the whole spectrum theme, the largest any section asks. |
| `bar.type` | `color` (one colour), `gradient` (a vertical gradient) or `image` (`bar.filename`, a picture stretched to the bar). |
| `bar.color`, `bar.gradient`, `bar.filename` | The bar's colour, gradient stops (`r,g,b` triples top to bottom) or picture. |
| `bar.width`, `bar.height`, `bar.gap` | The bar's size and the space between bars, in pixels. |
| `topping.height`, `topping.step` | A peak marker of that height, falling `step` pixels a frame after the bar drops. `0` for none. |
| `reflection.type`, `reflection.color`, `reflection.gradient`, `reflection.filename`, `reflection.gap` | A mirrored reflection below the bars, styled like the bars, `gap` pixels under them. |
| `bgr.type`, `bgr.color`, `bgr.gradient`, `bgr.filename` | The box's own background: a colour, a gradient or a picture. |

The [[Contracts]] page has the exact drawing rules, including how a bar picture and a reflection picture are scaled.

## The analyser

A section with a `style` is drawn by the analyser rather than by the bars above: anti-aliased shapes in the box, coloured from a palette, with peaks that hold and fall, in one of four channel layouts, mirrored and reflected as asked. The keys follow audioMotion-analyzer's controls, name for name where the meaning is the same and with the same defaults but for the level range, so a configuration made for one ports to the other; the picture keys of the section (`bgr.*`, `fgr.filename`) still apply around the box.

```ini
[studio]
style = bars
bins = 128
channels = 2
scale = log
layout = dual-vertical
palette = ember
color.mode = gradient
bar.space = 0.15
bar.round = True
peaks = True
peaks.hold = 500
gravity = 3.8
reflex = 0.25
reflex.alpha = 0.2
```

| Key | Default | Meaning |
| --- | --- | --- |
| `style` | | `bars`: the analyser. Absent or `legacy`: the engine's bars from the keys above. |
| `range` | `20, 22000` | The bands drawn, in hertz, a crop of the bank. |
| `level.range` | `-60, 0` | The decibels of an empty bar and of a full one. A band of the bank reads hotter than a browser's single bin, a full-scale sine reading 0 dB in its band, so the default is not audioMotion's `-85, -25`; a configuration ported from it wants its range raised by about 25 dB. |
| `level.scale` | `log` | `linear` draws the amplitude itself, raised to one over `level.boost` (default 1) to lift quiet bands. |
| `weighting` | `none` | `A`, `B`, `C`, `D` or `468`: a weighting curve applied to each band by its centre frequency. |
| `smoothing` | `0.5` | How much of the last frame's bar stays each frame: 0 follows every hop, 1 never moves. |
| `peaks`, `peaks.hold`, `gravity`, `peaks.fade` | `True`, `500`, `3.8`, `off` | A mark at each bar's peak, held for `peaks.hold` milliseconds, then falling at `gravity` thousands of pixels a second squared, or fading out over `peaks.fade` milliseconds instead (`on` is 750). |
| `bar.space` | `0.1` | The gap between bars: below 1 a share of a bar's pitch, else pixels. |
| `bar.round` | `False` | Rounded tops. |
| `bar.outline`, `line.width`, `fill.alpha` | `False`, `0`, `1` | Bars as outlines of `line.width` pixels, filled at `fill.alpha`. |
| `led`, `led.max`, `led.space`, `led.true` | `False`, `0`, `0.25, 0.3`, `False` | Bars as columns of LEDs: at most `led.max` per bar (0 fits them to the bar's width), gaps of `led.space` between them vertically and horizontally (a share of a cell or of the bar below 1, else pixels), and with `led.true` each LED in the colour of its own height, as a column of lamps. |
| `lumi` | `False` | Every bar full height, its brightness the level. |
| `alpha` | `False` | Each bar's opacity its level. |
| `mirror` | `0` | `1` draws the bands on the left half and their mirror image on the right, the treble meeting in the middle; `-1` the other way round, the bass meeting. |
| `layout` | `single` | `single` draws the two channels' average. `dual-vertical` draws the left channel on the top half rising and the right on the bottom half hanging from the middle. `dual-horizontal` draws the left channel on the left half and the right on the right. `dual-combined` draws both over each other, the right half transparent. A one-channel bank draws as `single` whatever is asked. |
| `palette` | `classic` | A shipped palette by name: `classic`, `orangered`, `prism`, `rainbow`, `steelblue`, `aurora`, `ember`, `ice`, `violet`, `mono`; or the theme's own stops separated by commas, each `#rrggbb`, `#rrggbbaa` or `(r,g,b[,a])`, with `@pos` for its place along the bar (0 the base, 1 the top; evenly spaced without) and `/level` for the bar level from which it takes over in `color.mode = level`. |
| `palette.left`, `palette.right` | the palette | A palette per channel in a dual layout. |
| `palette.split` | `False` | In `dual-vertical`, the palette runs over both halves: the top channel shows its upper colours, the hanging one its lower. |
| `palette.dir` | `v` | `h` runs the palette across the bands instead of along a bar. |
| `color.mode` | `gradient` | `gradient` paints the palette along each bar; `index` gives each bar one colour by its place across the bands; `level` gives each bar one colour by its level. |
| `reflex`, `reflex.alpha`, `reflex.bright`, `reflex.fit` | `0`, `0.15`, `1`, `True` | The bottom `reflex` share of the box shows the bars upside down at `reflex.alpha`, their colours multiplied by `reflex.bright`, squeezed to fit the share (`reflex.fit`) or cut. |
| `bgr.alpha` | `0.7` | How solid the box's black background is under the bars, letting the theme show through below 1. |

The [[Catalog]] offers a development reference theme, `1280x720_glass_analyser`, with four meters that show the analyser's looks (a rounded stereo pair with a split palette and a reflection, LED lamps mirrored, luminance bars side by side, outlines with an A-weighting) over a strip with the cover, the progress as an arc with the times, the title and the tickers, the type icon with the sample rate, the volume as an arc with the mute button inside and the number under it, the fanart covering its square, and the six transport buttons; an author starts from it.

The bank behind the analyser is the section's demand (`bins`, `channels`, `scale`, `window` above); a section with a `style` and no `bins` is measured at 256 bands. The peaks are the analyser's own, on the display; the tap's peak hold is what the previous engine's toppings use.

## What the bars show

The tap measures every stream on its way to the sound card and takes a 2048 point spectrum of it; the display receives 1024 bins up to half the sample rate. Bars are the two channels' average, squeezed with a logarithm so that a full scale tone reaches the top and quiet passages still move, and smoothed against the last frame so they fall rather than flicker. A theme cannot change that scale; it changes how the bars look.

## Cost

A spectrum is the most expensive thing a theme draws: each bar and its reflection is repainted whenever it moves. Glass paints only the boxes that changed, so a spectrum of sixty bars at 30 frames a second stays comfortable on a Raspberry Pi 4; on a Pi 3 or a Zero 2 W, keep the box small or the frame rate at 20.

## See also

- [[Meters-Reference]] for every key of a meter section.
- [[Themes]] for how a theme is put together and tested.
