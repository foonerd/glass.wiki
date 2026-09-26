# Themes

A theme is a folder of pictures and one `meters.txt` that says how Glass draws them: needles or bars over a background, album art, texts, times, indicators, a record and tonearm or a pair of reels, and a spectrum. Glass reads the theme format PeppyMeter Screensaver read, so every theme made for it runs as it is, and themes from the [[Catalog]] install with one press.

<p align="center"><img src="images/theme-turntable.png" width="640" alt="A turntable theme"></p>

## Where themes live

| Tree | What it holds |
| --- | --- |
| `/data/INTERNAL/glass/templates/<theme>/` | The meter themes: `meters.txt` and the pictures. |
| `/data/INTERNAL/glass/templates_spectrum/<theme>/` | The spectrum themes: `spectrum.txt` and the pictures, under the same folder name as the meter theme they belong to. |

Both trees survive an uninstall when "Do not delete themes" is on (the Themes tab of the [[Manager]]), and a reinstall never overwrites a theme that is there.

## A theme folder

```text
1280x720_MyDeck/
  meters.txt            the meters, one [section] each
  background.png        the meter background
  foreground.png        drawn above everything, for glass and bezels
  needle.png            the needle picture
  vinyl.png             a record, for a turntable
  tonearm.png           the arm
  reel_left.png         reels, for a cassette
  reel_right.png
  fonts/                fonts the theme brings for its time fields
  format-icons/         the theme's own format icons
```

The folder's name starts with the screen size the theme is drawn for, `1280x720_`, `800x480_`, `1920x1080_`, then a name. The [[Manager]] lists themes by that size, and the [[Catalog]] filters on it.

## Pictures

| Picture | What Glass expects |
| --- | --- |
| Background (`bgr.filename`) | The meter's face, opaque where the meters are. Its size is the meter's size. |
| Foreground (`fgr.filename`) | Transparent where the meters show through; drawn last. |
| Needle (`indicator.filename`) | Transparent around the needle, drawn pointing as it does at `start.angle`; Glass turns it to the level. |
| Record (`vinyl.filename`) | Transparent around the disc, its centre at `vinyl.center`. |
| Tonearm (`tonearm.filename`) | Transparent around the arm, drawn at its rest angle; the pivot is `tonearm.pivot.image`. |
| Reels (`reel.<side>.filename`) | Transparent around the reel, the hub at `reel.<side>.center`. |
| Screen (`screen.bgr`) | A full screen picture behind a meter smaller than the screen. |

PNG with alpha for anything transparent. JPEG does for an opaque background. Pictures are read once per meter and kept; a large background costs memory, not time.

## Coordinates and angles

The origin is the top left corner; x grows to the right, y downwards. Angles are in degrees: 0 points right, positive angles turn counter clockwise, negative ones clockwise. A needle sweeping from `start.angle = 45` to `stop.angle = -45` swings from upper left to upper right.

<p align="center"><img src="images/tonearm-reference.png" width="560" alt="Angles on a turntable theme"></p>

## Drawing order

From the back to the front:

1. The screen picture and the meter background.
2. Artwork with `zorder = background`: folder layers and fanart.
3. The needles or bars, and the spectrum.
4. Reels, then the record, then album art, then the tonearm.
5. Indicators.
6. Texts and times.
7. Artwork with `zorder = overlay`.
8. The foreground picture.

Glass repaints only the boxes whose content changed, so a large still background costs nothing per frame; what moves is what is paid for.

## Kinds of theme

| Kind | What it has | What moves |
| --- | --- | --- |
| Meter | Needles or bars, texts, art | The needles or bars, the texts as they scroll. |
| Spectrum | A spectrum box, with or without meters | The bars and their reflection. |
| Turntable | `vinyl.center`, `tonearm.*`, or `albumart.rotation = True` | The record and its label, the arm as the track plays. |
| Cassette | `reel.left.center` or `reel.right.center` | The two reels, faster and slower as the tape moves when spools are adaptive. |

<p align="center"><img src="images/theme-cassette.png" width="640" alt="A cassette theme"></p>

A theme that only means to show still album art must not set `albumart.rotation = True`, or it becomes a turntable.

## Making a meter theme

1. Draw the background with the meter faces, and a needle pointing as it should at silence.
2. Write `meters.txt`:

```ini
[My VU Meter]
meter.type = circular
channels = 2
bgr.filename = background.png
fgr.filename =
indicator.filename = needle.png
start.angle = 45
stop.angle = -45
distance = 100
left.origin.x = 200
left.origin.y = 300
right.origin.x = 600
right.origin.y = 300
meter.x = 0
meter.y = 0
```

3. Add what the theme shows around the meters:

```ini
config.extend = True
albumart.pos = 50,50
albumart.dimension = 200,200
playinfo.title.pos = 300,50,bold
playinfo.artist.pos = 300,80,regular
playinfo.title.maxwidth = 400
playinfo.artist.maxwidth = 400
time.remaining.pos = 300,120
font.color = 255,255,255
```

4. Put the folder under `templates/`, or zip it and upload it on the Manager's Themes tab. The Manager draws its previews at once.

Every key is in the [[Meters-Reference]].

## Making a turntable theme

```ini
[My Turntable]
meter.type = circular
config.extend = True
bgr.filename = turntable_bgr.png
fgr.filename = turntable_fgr.png

vinyl.filename = vinyl_disc.png
vinyl.pos = 100,50
vinyl.center = 300,250
vinyl.direction = cw

albumart.pos = 200,150
albumart.dimension = 200,200
albumart.rotation = True
albumart.rotation.speed = 1.5

tonearm.filename = tonearm.png
tonearm.pivot.screen = 550,100
tonearm.pivot.image = 40,30
tonearm.angle.rest = -70
tonearm.angle.start = -45
tonearm.angle.end = -15
```

The record turns at `albumart.rotation.speed` turns a minute with the album art as its label; the arm drops when playback starts, follows the track and lifts at its end.

## Making a cassette theme

```ini
[My Cassette]
meter.type = linear
config.extend = True
bgr.filename = cassette_bgr.png

reel.left.filename = reel.png
reel.left.pos = 100,150
reel.left.center = 150,200
reel.right.filename = reel.png
reel.right.pos = 300,150
reel.right.center = 350,200
reel.rotation.speed = 2.0
reel.direction = ccw
```

`reel.left.filename = cdart.png,reel.png` puts a picture from the track's folder on the reel when there is one.

## Playback indicators

Volume, mute, shuffle, repeat, play state and progress, each a LED or a set of pictures. The reference has every style; two to start with:

```ini
mute.pos = 50,680
mute.led = 16,16
mute.led.shape = circle
mute.led.color = 64,64,64,255,0,0

playstate.pos = 50,640
playstate.icon = stop.png,pause.png,play.png
playstate.icon.glow = 4

progress.pos = 50,700
progress.dim = 400,4
progress.color = 0,200,255
progress.bg.color = 40,40,40
```

<p align="center"><img src="images/playback-indicators.png" width="640" alt="Playback indicators"></p>

## Looking at a theme without the player

`glass` reviews a theme from the command line on the player, or on any machine with the theme in a Glass home:

```text
glass --list                                     the installed themes and their meters
glass --headless --snapshot out --theme 1280x720_MyDeck --settle 2
                                                  a PNG of every meter of the theme, after two seconds
glass --theme 1280x720_MyDeck --meter "My VU Meter" --fps 30
                                                  the meter on screen, the player's configuration untouched
```

The Manager's previews are made the same way. The [[Tests]] page has the rest of the review workflow.

## Sharing a theme

Zip the folder (and its spectrum twin under `templates_spectrum/` when it has one) and open a pull request on [peppy_templates](https://github.com/foonerd/peppy_templates); the catalog index is generated from the repository and every Glass player sees the theme on its Catalog tab. The repository's contributing guide has the layout it expects.

## Previews

The Manager draws a preview of every meter with the display itself, so a theme needs no preview picture for the Themes tab. A `preview.png` in the folder is still worth adding: the [[Catalog]] index uses it as the thumbnail of a contributed theme.

## Fonts and styles

The third value of a text position, `playinfo.title.pos = 830,205,bold`, picks the style: `light`, `regular`, `bold` or `italic`. Each style has its size in the theme (`font.size.light`, `font.size.regular`, `font.size.bold`, `font.size.italic`) and the digital font its own (`font.size.digi`). The font files come from the display's configuration and serve every theme; a theme brings its own font for a time field with `time.<field>.font`. Italic is a true italic face for Latin, Cyrillic and Greek, upright for scripts without one.

## Format icons

A theme may bring its own icons for formats and services under `format-icons/` in its folder: `flac.png`, `wav.png`, `tidal.svg`. A PNG is drawn as it is; an SVG is tinted with `playinfo.type.color`. Anything the theme does not bring comes from the plugin's own icons and Volumio's.

## Artwork layers

Besides album art, a theme can show pictures from the playing track's folder (a back cover, a logo) in up to five boxes, and an artist fanart slideshow in another box, each behind the meters or above them. The [[Meters-Reference]] has the keys; the [[Artwork]] page has where the pictures come from.

## What costs

Glass repaints only the boxes that change, so a large still background is free after the first frame. What is paid for each frame is what moves: needles, a spectrum's bars, a turning record or reel, scrolling text, a fanart fade. A theme for a Raspberry Pi 3 or a Zero 2 W keeps the spectrum small, turns its pictures at the Rotation section's Low or Medium rate, and uses a screen sized picture set rather than a larger one scaled down. Pictures are kept in memory at their drawn size; a 1920x1080 background costs eight megabytes.

## Common mistakes

| What you see | What to look at |
| --- | --- |
| A picture missing | The file name's case, and that the file sits in the theme folder. |
| A record or reel turning about the wrong point | `vinyl.center` and `reel.<side>.center` are screen coordinates, not points inside the picture. |
| The needle pointing the wrong way | `start.angle` and `stop.angle`, and how the needle is drawn in its picture. |
| The arm off the record | `tonearm.pivot.image` against the picture, then the three angles. |
| Text never scrolling | `playinfo.<field>.maxwidth` unset, or the Scrolling section of the settings page at a speed of 0. |
| A theme meant to be still turning into a turntable | `albumart.rotation = True`. |
