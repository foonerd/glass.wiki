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

## What the bars show

The tap measures every stream on its way to the sound card and takes a 2048 point spectrum of it; the display receives 1024 bins up to half the sample rate. Bars are the two channels' average, squeezed with a logarithm so that a full scale tone reaches the top and quiet passages still move, and smoothed against the last frame so they fall rather than flicker. A theme cannot change that scale; it changes how the bars look.

## Cost

A spectrum is the most expensive thing a theme draws: each bar and its reflection is repainted whenever it moves. Glass paints only the boxes that changed, so a spectrum of sixty bars at 30 frames a second stays comfortable on a Raspberry Pi 4; on a Pi 3 or a Zero 2 W, keep the box small or the frame rate at 20.

## See also

- [[Meters-Reference]] for every key of a meter section.
- [[Themes]] for how a theme is put together and tested.
