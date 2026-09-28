# Contracts

Glass reads these. It does not rename them in the first cut. A change here is its own migration.

## Levels and spectrum

The display reads the tap's ring, described under The tap below: the peak of each channel and the raw spectrum, a hop at a time. From those it makes what a theme expects. The level falls no faster than 500 ms from full scale to nothing, as the old scope had it, then goes through the conditioning below. The theme's bins are cut from the raw spectrum on the old logarithmic mapping of the two channels' average, smoothed at 60 percent against the last value, and squeezed with a logarithm onto the theme's `max.value`. A ring that has not been written for half a second reads as silence, so the needles fall when the player stops; a ring gone for three seconds is looked for again once a second.

## Frame rate

`[current] frame.rate` in the plugin's `config/meter.txt`. The UI allows 10 through 60. Missing file or key is 30. The player sleeps `1 / frame.rate` between steps.

## Theme size

`meter.folder` is `WIDTHxHEIGHT` plus optional text. That is the frame size. `screen.width` and `screen.height` override it when both are set. The background file is `bgr.filename` in `meters.txt`, or `screen.bgr` when the meter sets one. The picture is copied at its own size and is not scaled.

## Meter selection

`[current] meter` names one section of `meters.txt`, or is `random`, or a comma list of sections. `random` draws every section of the file once before starting over; a list cycles in order. The meter changes after `random.meter.interval` seconds (default 60), or with the next title when `random.change.title` is true, in which case the timer does not run. A change reloads the meter's pictures, fonts and text motion. `meter.visible = False` in a section that sets `config.extend = True` hides the needles.

## Meter types

`meter.type` in the meter section is `circular` or `linear`; `channels` is 2 (default) or 1. Every origin below is offset by `meter.x` and `meter.y`, and may lie off screen.

A circular meter turns the `indicator.filename` picture about an origin: `left.origin.x/y` and `right.origin.x/y`, or `mono.origin.x/y` for one channel showing the mono level. The picture's bottom centre sits on the origin and its centre `distance` pixels along the needle. The angle is `start + (stop − start) x level`, positive degrees to the left of vertical. `left.start.angle`, `left.stop.angle`, `right.start.angle` and `right.stop.angle` give a channel its own pair; when the shared `start.angle` and `stop.angle` are absent, the left pair stands in. `left.needle.flip` and `right.needle.flip` mirror that channel's picture before it turns. `steps.per.degree` is not used: the needle turns to the exact angle.

A linear meter shows the picture as a bar. Its steps are `position.regular` of `step.width.regular` pixels, then `position.overload` of `step.width.overload`; a level reaches step `floor(level x (regular + overload + 1))`, and the bar is that step's width in pixels, at least one. The channel origins are `left.x/y` and `right.x/y`, or `mono.x/y` for one channel. `direction` says which end of the picture shows and where it is anchored:

| Direction | Left channel | Right channel |
| --- | --- | --- |
| `left-right` (default) | the first `w` columns, at the origin | same |
| `right-left` | the last `w` columns, ending at the picture's right edge | same |
| `bottom-top` | the last `w` rows, ending at the picture's bottom edge | same |
| `top-bottom` | the first `w` rows, at the origin | same |
| `edges-center` | the first `w` columns, at the origin | the last `w` columns, ending at the origin when `flip.right.x` is set, else starting at it |
| `center-edges` | the last `w` columns, ending at the origin | the first `w` columns, at the origin |

`indicator.type = single` draws the whole picture moved by `w` pixels along the direction instead. `flip.left.x` and `flip.right.x` mirror a channel's picture. `meter.visible = False` under `config.extend` draws no level at all.

## Spectrum

A meter with `config.extend = True` and `spectrum.visible = True` shows the spectrum that `spectrum.name` names in the theme's spectrum file, in a box `spectrum.size` wide and high. The spectrum engine's own `config.txt` in the `spectrum` directory beside the player's handlers gives `base.folder`, `spectrum.folder`, `size` (bins in one pipe record, default 20) and `max.value` (a raw bin of this value is a full bar, default 100). `<base.folder>/<spectrum.folder>/spectrum.txt` holds one section per spectrum. `spectrum.pos` in the meter section is not read; the section's own position is.

In a section, `spectrum.x` and `spectrum.y` place the box on screen, and everything is clipped to it. A fill is one of: `color` with `r,g,b` or `r,g,b,a`; `gradient` with `(r,g,b[,a]),(r,g,b[,a]),...`, the first colour at the bottom; `image` with a file in the spectrum folder; `image.extended` with a file stretched to the layer. `bgr.type` with `bgr.color`, `bgr.gradient` or `bgr.filename` is the background, a plain picture at its own size, and `player.bgr` or nothing draws none; `fgr.filename` is a picture over everything. The background and the foreground are centred in the box.

`bar.type` with `bar.color`, `bar.gradient` or `bar.filename` builds the bar picture at `bar.width` by `bar.height`; both picture kinds are stretched to it. A bar rises in `bar.height / steps` pixel steps: a raw bin scaled to the bar height is rounded up to a whole step. Bar `n` shows the bottom `height` rows of its picture at `origin.x + n x (bar.width + bar.gap)` inside the box, rising from the baseline `origin.y`. `reflection.type` with its colour, gradient or file builds a picture of the bar's size the same way, and the bar's reflection shows its top `height` rows from `reflection.gap` below the baseline. With `topping.height` and `topping.step`, a slice of the bar picture that tall stays a step above the top of a bar that drops and falls `topping.step` pixels a frame until the bar reaches it again; it is not drawn while it rests on the bar.

## Level conditioning

`[data.source]` in the plugin's `config/meter.txt` shapes the tap's levels before they are plotted, in this order: each raw value is scaled from `volume.max.in.pipe` to `volume.max` and multiplied by the gain, then truncated to a whole number; the gain is `volume.gain.db` (unity at 0) times the live value in dB read from the file `volume.gain.db.source` once a second, when set. `mono.algorithm` derives mono from the scaled pair: `average` (default) or `maximum`. `stereo.algorithm` combines each channel with its previous plotted value: `new` (default) takes the new value, `average` the mean of both, `logarithm` maps `20 · log10(new / previous)` clamped to −20 ... 3 dB onto 0 ... 100. `smooth.buffer.size` (default 0) plots the mean of the last that many results, from a buffer that starts full of silence.

## Theme text

Fonts come from `[current]` in the plugin's `config/meter.txt`, one key per style: `font.light`, `font.regular`, `font.bold`, `font.italic` and `font.digi`. A value of `builtin`, or none, is the plugin's face of that style in the `fonts` directory beside the player's handlers (PeppyFont Light, Regular, Bold and Italic; `DSEG7Classic-Italic.ttf` for the clock); an absolute path to a file that exists is that file (a font uploaded through the Manager); anything else is a file name joined with `font.path`. An older configuration's `use.system.fonts = False` sets every style to the built-in face. A character the face lacks is drawn from the built-in regular face.

Each meter in `meters.txt` places its texts. A position is `x,y` or `x,y,style`; the top of the line sits at `y`. A font size is the em in pixels, as FreeType sizes a face for pygame; the baseline sits the face's ascent below the top, rounded up to a whole pixel, and the line is ascent to descent high, rounded up, so a line lands on the same rows as PeppyMeter's. A character the face lacks is taken from the built-in regular face at the same em, on the same baseline.

| Key | Text | Default style |
| --- | --- | --- |
| `playinfo.title.pos` | Title | `bold` |
| `playinfo.artist.pos` | Artist, or `Artist - Album` when the meter has no album line | `light` |
| `playinfo.album.pos` | Album on its own line | `light` |
| `playinfo.samplerate.pos` | `samplerate bitdepth` as the player reports them | `light` |
| `time.remaining.pos` | `mm:ss` left in the track, red in the last ten seconds, absent when the source has no length | `digi` |
| `time.elapsed.pos` | `mm:ss` played | `digi` |
| `time.total.pos` | `mm:ss` of the track's length | `digi` |

Colours are `playinfo.title.color`, `playinfo.artist.color`, `playinfo.album.color`, `playinfo.samplerate.color` and `time.remaining.color`, falling back to `font.color`, then white; the samplerate line takes `playinfo.type.color` first. `time.elapsed.color` and `time.total.color` fall back to the remaining colour. Sizes are `font.size.light`, `font.size.regular`, `font.size.bold`, `font.size.italic` and `font.size.digi`, with the player's defaults 30, 35, 40, the regular size, and 40. The style word `italic` uses `font.italic`, or `PeppyFont-Italic.ttf` beside the player's handlers, and falls back to the regular face.

### Time

The remaining time is the track's length minus the whole seconds played, truncated; `218.051` with `4.356` played shows `03:34`. Position advances once a second between the player's reports while the status is `play`. Elapsed is the whole seconds played, total the whole seconds of length.

A time field's style word is `digi` or absent for the clock font, `light` or `bold` for those text fonts, and any other word for the regular font. In the clock style, `time.<field>.font` names a font file of its own, found as an absolute path, then inside the theme folder, then under `font.path`, and falling back to the clock font, and `time.<field>.fontsize` sets its size, default `font.size.digi`. In a text style the field uses that style's size.

While the player keeps the display up after a pause, it writes `/tmp/glass_persist` as `seconds:start_ms:mode`. With mode `countdown` and a status other than `play`, the remaining field shows the seconds left of that period in orange (`242,165,0`); with `freeze` or no file it shows the track time. The file is read once a second with the player state.

### Boxes, alignment and scrolling

Every title, artist, album and next line has a box: its own `playinfo.<field>.maxwidth`, else `playinfo.maxwidth`, else the width left on screen from its position minus 20 pixels, or six tenths of the screen when the lines are centred. `playinfo.align` is `left` (default), `center` or `right` and places a text that fits; the legacy `playinfo.center = True` means centred. A text wider than its box moves: it runs to its end, pauses 400 ms, and comes back, drawn at the box's left edge minus its offset and clipped to the box.

Speed comes from the player's `[current] scrolling.mode`: `default` is 40 pixels a second everywhere; `custom` takes `scrolling.speed.title`, `.artist` and `.album`; otherwise the meter's `playinfo.scrolling.speed.title`, `.artist`, `.album`, then its `playinfo.scrolling.speed`, then 40.

### Next track

`playinfo.next.title.pos`, `playinfo.next.artist.pos` and `playinfo.next.album.pos` show the track after the current one in the player's queue, each with its own colour and maxwidth, in the regular style unless the position says otherwise. The queue is read once a second only when a meter uses them.

### Ticker

`playinfo.ticker = True` adds one line at `playinfo.ticker.pos`: artist, title and album, non-empty parts only, joined by `playinfo.ticker.separator` (default ` · `) with `playinfo.ticker.space_between` spaces on each side, then `Next: Artist - Title` when `playinfo.ticker.append_next` is set and a next track exists, then `playinfo.ticker.end_spaces` spaces (default 8). Three copies of that segment loop without a pause in `playinfo.ticker.direction`, `rtl` (default) or `ltr`, at `playinfo.ticker.speed` or the meter's scrolling speed. `playinfo.ticker.maxwidth` is always capped to the visible width from the position. `playinfo.ticker.color` defaults to the title colour. `playinfo.ticker.replace = True` hides the separate title, artist, album and next lines. Values are trimmed as the player's parser trims them, so spacing around the separator comes from `space_between`.

## Album art

The player reports the art location in its state. A location that starts with `/` is a path the player serves on `localhost:3000`; anything else is fetched as given. The answer must carry an image content type. `intake` fetches in the background with a three second limit and keeps the bytes under the temp directory, keyed by the location; a picture fetched earlier for the same location is reused.

The meter places the picture with `albumart.pos` as `x,y` and `albumart.dimension` as `w,h`. Both are required. The picture is decoded by content and stretched to `w` by `h`, drawn over the screen picture and under the meter face. `albumart.mask` names a picture in the theme folder; it is stretched to the box and its white is cut away, its black kept. `albumart.border` is a width in pixels drawn inside the box in `font.color`.

## Folder layers

A meter may show up to five pictures from the playing track's folder, `folderlayer.1.*` to `folderlayer.5.*`, plus the legacy `folderlayer.*` when `folderlayer.enabled = True`. A layer exists when it has `pos` (`x,y`) and `dimension` (`w,h`). `files` lists names to try in order, default `back.png, Back.png, back.jpg, Back.jpg, logo.png, Logo.png`; a name with a slash, a `..`, or an extension other than png, jpg, jpeg, gif or webp is skipped. The track's folder is its location as the player reports it, without a leading `music-library/` or `mnt/`, under `/mnt`; the first file that exists is shown and the folder is looked up again only when the track's folder changes. A source that is not a file shows nothing.

`scale` is `fit` (default: kept in proportion and centred in the box) or `stretch`. `border` is a width in pixels drawn inside the box in `font.color`, only when a picture is shown. `zorder` is `overlay` (default) or `background`.

## Artist fanart

A meter offers a fanart slot with `fanart.pos` (`x,y`) and `fanart.dimension` (`w,h`); `fanart.scale` is `fit` (default) or `stretch`, `fanart.zorder` `background` (default) or `overlay`. Whether anything shows is the player's decision: Glass asks the player's `glass_artistfanart` endpoint (`POST /api/v1/pluginEndpoint` with the artist and the track location) and gets the picture references, the interval in milliseconds, the transition (`none`, `fade`, `merge`), its length, and the order (`sequential`, `random`). A reference is a path under `/data/plugins`; when that file is missing it is fetched through `/albumart?sectionimage=` instead.

The set is asked for when the artist changes, and asked again on every track change and whenever the interval has passed since the last advance; an answer with a different set restarts the show, an answer with the same set moves it one picture on. Sequential order takes the next picture round the set; random order takes any other picture. The starting picture and the time of the last advance are remembered per artist and set for as long as the player runs, and a new artist with no memory starts at the first picture, or at random in random order. The first picture of a new set fades or merges in from what is below.

A `merge` crossfades the old picture out and the new one in over the transition length. A `fade` takes the old one out over the first half and the new one in over the second, or the new one in alone when there is no old picture. The length is at least 50 ms.

## Turntable

`rotation.quality` in the player's `[current]` paces turning pictures: `low`, `medium` (default) and `high` are the engine's presets, and `custom` takes `rotation.fps` and applies `rotation.speed` as a multiplier to every turning speed; the presets multiply by one. `reel.direction` is the default turning direction, `cw` or `ccw`.

A record is `vinyl.filename` with `vinyl.center`, the point it turns about; `vinyl.pos` is kept for themes that set it; `vinyl.dimension` stretches the picture first; `vinyl.direction` overrides the default. `vinyl.filename` is a theme picture, or `album,theme` to prefer the file `album` from the playing track's folder with `theme` as the fallback (`,theme` is the theme alone). The record turns at `albumart.rotation.speed` turns a minute while the player plays, while a stop is only a transition, and while the tonearm moves; when playback stops it slows to a halt over the tonearm's lift time (a second and a half without a tonearm) with an ease-out. A meter with a tonearm and no record but a reel turns that reel as the record, at `reel.rotation.speed` when the art speed is not set.

`albumart.rotation = True` turns the album art with the record, on the record's centre (its own centre when there is no record), at `albumart.rotation.speed`. Turning art is cut to the ellipse of its box when it has no `albumart.mask`; a spindle of radius 5 and a ring of radius a tenth of the box (at least 3) are drawn on the centre in `font.color`, and `albumart.border` becomes a round border.

A tonearm is `tonearm.filename` with `tonearm.pivot.image` (the pivot inside the picture) placed on `tonearm.pivot.screen`; the picture is drawn unturned at 0 degrees and positive angles turn it counter-clockwise, so `-90` points down. It rests at `tonearm.angle.rest`, drops onto the record over `tonearm.drop.duration` seconds to the angle the track's progress gives between `tonearm.angle.start` and `tonearm.angle.end`, follows the progress, and lifts back over `tonearm.lift.duration` when playback stops, when less than a second and a half remains, or when the progress jumps by more than two degrees, in which case it drops again where the track now is. Moves ease out. Progress is the position over the track's length; a source without a length keeps the arm at rest.

## Cassette

A meter with a reel centre and no tonearm or record is a cassette. `reel.left.filename` and `reel.right.filename` are theme pictures, or `album,theme` to prefer the file `album` from the playing track's folder, scaled to the theme picture's size, with `theme` as the fallback; `reel.left.center` and `reel.right.center` are the points they turn about, and `reel.left.pos` and `reel.right.pos` are kept for themes that set them. Both reels turn at `reel.rotation.speed` turns a minute while the player plays or a stop is only a transition, in `reel.direction` from the meter, else from the player's `[current]`, default `ccw`. Under `rotation.quality = custom`, `spool.left.speed` and `spool.right.speed` from the player scale each reel; the presets scale by one.

`spool.adaptive` in the meter, else in the player's `[current]`, makes the reels follow the tape: with counter-clockwise reels the left one is the supply, turning at half speed when the tape starts and one and a half times at the end, and the right one the take-up, the other way round; clockwise reels swap the roles. The factor moves with the playback progress.

## Queue mode

`queue.mode = queue` in the player's `[current]` makes progress run over the whole queue: the lengths of the tracks before the playing one plus its position, over the sum of every track's length, with the time left measured to the end of the queue. The queue is read from the player every ten seconds. Track progress applies when the queue is empty or has no length, when the playing track has no length, or when the source is a stream (`volatile`). Reels and the tonearm follow this progress.

## Indicators

All indicators need `config.extend = True` in the meter. Each has a `*.pos`.

`mute`, `shuffle`, `repeat` and `playstate` show one state. With `*.led` (`w,h`) the state is a shape, `*.led.shape` `circle` (default) or `rect`, in the colour its state takes from `*.led.color`, a list of `r,g,b` triples in state order: mute is off, muted, zero volume; play state is stop, pause, play; repeat is off, all, single, and a fourth triple adds infinity; shuffle is off, on, with a third legacy infinity, and six values are read as on then off. Without `*.led`, `*.icon` lists one picture per state in the theme folder, an empty name being a state with no picture. A state past the last takes the last. `*.led.glow` or `*.icon.glow` is a blur radius in pixels; a glow is the shape, or the picture's own alpha, in `*.led.glow.color` or `*.icon.glow.color` per state (the LED colour, or white behind a picture, when absent) at `*.glow.intensity` (default 0.5), blurred by the radius and drawn behind; the canvas grows by twice the radius on every side and `*.pos` is its top left. Mute is muted when the player says so, zero when the volume is 0, else off; shuffle follows the player's random flag; repeat is single before all; infinity playback, which the plugin's channel reports, lands on the repeat indicator's fourth state when the theme has one, else on the shuffle indicator's third; without a channel it is never shown.

`volume` and `progress` are gauges of a value from 0 to 100. `*.style` is `numeric` (volume default), `slider` (progress default), `knob` or `arc`. `numeric` writes `42%` at `*.pos` in the regular font at `*.font.size` (default 24) in `*.color`. A `slider` without `*.slider.tip` is a bar in the `*.dim` box, `*.bg.color` under `*.color`, filled left to right or bottom to top when `*.slider.orientation` is `vertical` (or, for another word, when the box is taller than wide); `*.fill.radius` rounds its ends; `progress.border` draws a border in `progress.border.color`. A `slider` with `*.slider.tip` draws `*.slider.track` at the position, then the tip at `*.slider.travel` (`start,end` pixels; 100 % at `start` and 0 % at `end` when vertical, 0 % at `start` and 100 % at `end` when horizontal, default the box less the tip), centred across the box, moved by `*.slider.tip.offset`; `*.fill.color` draws a tail from the zero end to the tip's centre, `*.fill.width` thick (default the tip's size), moved by `*.fill.offset` and rounded by `*.fill.radius`. A `knob` turns `*.knob.image` about the box's centre from `*.knob.angle.start` at 0 to `*.knob.angle.end` at 100, degrees counter-clockwise from the right. An `arc` fills the ring `*.arc.width` inside the box's ellipse from `*.arc.angle.end` round to `*.arc.angle.start` in `*.bg.color`, and from the value's angle round to `*.arc.angle.start` in `*.color`. `progress.marker.N.pos` (percent), `.image` or `.label` and `.fontsize` (default `progress.font.size`) mark points along the bar or arc, numbered from 1 until the first missing position; `progress.head.image` moved by `progress.head.offset` sits at the value.

## Controls

`touch.interactive` in the player's `[current]` is `theme` (default), `on` or `off`. A meter's controls act when the value is `on`, or when it is `theme` and the meter sets `interactive = True` or has buttons; never when it is `off`. The controls are the meter's buttons, `button.<name>.pos` with `image` (a picture from the theme folder, drawn after the indicators, its size the button's; a second picture in the list draws instead while the button is active, by its action and the player's state, or while a finger is on it) or `size`, and `action` (`toggle`, `play`, `pause`, `stop`, `next`, `previous`, `meter.next`, `meter.previous`, `mute`, `random`, `repeat`, `dismiss`), then the play state, mute, shuffle and repeat indicators (a LED's box its size, a picture's the picture's in its state), then the volume and progress gauges (their `*.dim` box). A pointer event arrives in the frame's pixels: a fitted window's are scaled by the window, an unfitted one's have the frame's offset taken off. A tap is the first control whose drawn box holds the lift point, buttons before indicators, else the nearest whose grown box does: every box grown to at least twice `touch.margin` (default 24) on each axis, centred, a gauge's long axis reaching half a margin past each end. A tap sends the channel command the control names: `toggle` for the play state, `volume toggle` for mute, `random` with the state flipped, `repeat` with the next of off, all, single; a gauge tap sends `volume` at the fraction along it (left to right when wider than tall, bottom to top otherwise, clamped) or `seek` at the fraction of the track's length. A finger down on a gauge's region drags it until it lifts: the scene's volume or progress shows the finger's value meanwhile, `volume` is sent at most every 150 ms while moving and at the lift, `seek` at the lift only. `meter.next` and `meter.previous` step the rotation at the next frame (a list steps back; a random rotation draws another); `dismiss` does what `exit.on.touch` does. A touch no control took follows `exit.on.touch`, or on a remote plays or pauses.

## The browser face

The pipeline compiled to WebAssembly (`bins/glass-face`) draws the meters in a browser page from the same configuration, theme, fonts and icons a remote display brings, and the same hops the remotes receive. The module has no file system and no clock: the page puts every file into a table under `/glass`, by the path a remote's home would give it, and the page's clock comes in with every frame. The exports, in the order the page calls them: `configure` with the manager's `/api/remote/config` answer (the two configuration files go into the table, pointed into `/glass`; the fonts and icons to fetch come back as a plan of path, route and checksum); `theme_files` with the `/api/themes/<theme>/files` answer (the theme's files as a plan); `put_file` for every file of both plans; `start` with the meter to show, empty for the configuration's, which reads the theme as the display reads it; then `hop` for every frames datagram, `event` for every line of the plugin's, and `frame` at the theme's rate, which answers with the RGBA bytes of `frame_width` by `frame_height`. `frame_rate` is the configuration's rate. `pointer` takes a finger or mouse event in the frame's pixels (0 down, 1 move, 2 up) against the meter's controls, the same regions, taps and drags as on the player's screen (the section on controls above), and answers with what it asked for as JSON: `{"command":{"name","value"}}`, which the page posts to `/api/face/command`; `{"meter":"<name>"}` when a button stepped the rotation, the module having put that meter on show; `{"dismiss":true}`, which leaves full screen. The controls act when the player's setting says so, as for the player's own display. Strings and bytes cross through `alloc` and `free`; an answer is read at `answer_ptr` for `answer_len` bytes, until the next call that answers. The frames reach the page as an event stream: the daemon serves its datagrams on a local socket (`glass-serve --face`), one `data:` line per datagram in base64 and a comment after ten seconds of silence, and the manager proxies that at `/api/face/events` as `hop` events, adds the plugin's lines as `plugin` events (the last config, state, showing and infinity first), and says with `feed` events whether frames flow. On the player the daemon runs whenever the plugin does; the port opens only while remote displays are served (`--local` otherwise).

## Start and stop

`start.animation = True` in the player's `[current]` fades the first frame in: the frame is covered in `transition.color` (`black`, default, or `white`) at `transition.opacity` percent (default 100) and the cover thins to nothing over `transition.duration` seconds (default 0.5); `transition.type = none` turns every fade off. Each later meter of a random or list rotation fades in the same way whether or not `start.animation` is set. The engine's lock file `peppy_fade_lock` in the temp directory is touched when a fade starts, and a fade is skipped while the file is younger than the duration plus one second, so a player and Glass restarting within that time do not fade twice. When the window closes after a fade in, the frame fades out under the same cover before Glass exits.

After every start and every meter change, the levels and the spectrum bars rise to their values over 0.7 seconds in ten equal steps, as the engine raises its full scale.

## Drawing order

From the bottom: the screen picture, the meter face, the reels, the record, the album art, background folder layers, background fanart, the needles or bars, the spectrum, the texts and the time, the tonearm, the indicators, the type area, overlay folder layers, overlay fanart, and the meter foreground last.

## Type area

`playinfo.type.pos` places the area. `playinfo.type.dimension` is its box; `1,1`, zero or absent means no box, which only text mode accepts. `playinfo.type.mode` is `icon`, `text` or `both`; the meter's value wins over the player's `[current]` value, and the default is `icon`. `playinfo.type.align` is `left`, `center` or `right` inside a box, default `center`. `playinfo.type.color` colours the label and tints an SVG icon, and defaults to `font.color`. `playinfo.type.fontsize` sets the label size; absent, it is the samplerate size, or inside a box the smaller of that and `0.45 x height`, at least 10. The label uses the samplerate font style.

The key is the reported track type in lower case with spaces as underscores, `dsf` as `dsd`, cut at the first character outside `a-z`, `0-9` and `_`, then the aliases the player uses (`webradio` is `radio`, `tidal_connect` is `tidal`, and so on). The icon is `format-icons/<key>.png` then `.svg` in the theme folder, then `<key>.svg` beside the player's handlers, then Volumio's stock set, matched ignoring case. An SVG is rendered with resvg fitted inside the box and tinted with the type colour; a PNG keeps its colours. Without an icon the label is drawn: proper case for known services, upper case otherwise. In `both` mode the icon sits on the left in a square of the box's shorter side and the label three pixels to its right.

## Process boundary

The Volumio plugin is the process that starts and stops the player binary. It lives in `plugin/` in the glass repo and is packaged by `scripts/package.sh`; `run_glass.sh` sets up the display and starts `glass` with `GLASS_HOME` pointing at the plugin's directory. Under that home the binary reads `config/meter.txt` and `config/spectrum.txt`, and finds the clock font and the fallback face in `fonts` and the player's icon set in `format-icons`. `GLASS_CONFIG` names another meter configuration for a review; its spectrum configuration, fonts and icons are found from it the same way. `GLASS_CHANNEL` names the plugin's socket with the player's state; the section on the channel has its lines.

While a window is open, `glass` creates the run flag `/tmp/glass_running` (mode 777) as it starts and removes it as it leaves. The plugin stops the player by removing the flag: `glass` checks it twice a second and leaves within half a second, fading out first when it faded in. A finger or a mouse button lifted on the window ends the player when the theme sets `exit.on.touch` or `stop.display.on.touch`, unless it lands on one of the theme's controls while the controls are on (the section on controls above); before leaving it writes `1` into the file named by the `GLASS_DISMISS_FILE` environment variable, which the launcher sets, but only while the run flag still stands, so the plugin can tell a person's dismiss from its own stop and re-arm its timeout. Closing the window from outside ends the player without the marker. `position.type = center` (default) centres the frame in the window; any other value puts its top left at `position.x`, `position.y`. The pointer is hidden.

Skins and fonts stay files. `SkinDesc` names them. `expose` opens the image files.

## The tap

`glasstap` is an ALSA PCM plugin: the player's ALSA chain names it as a PCM of `type glasstap` with a `slave` (and `pcm_type.glasstap { lib ... }` pointing at the library), and every stream opened on it passes through to the slave byte for byte, in the format the player and the slave agreed, so PCM, DoP and native DSD arrive bit-perfect. Inside the player's process the audio thread copies each period across a lock-free relay, marked with the time it arrived, and a thread of the tap's own measures the samples a hop at a time, 1024 frames by default, and publishes each hop into a shared ring when its audio is heard: a period written at once is heard over the period's length after the buffer ahead of it, which the tap takes from the buffer and period the player asked for, so the ring fills evenly and in step with the sound whatever a player's period is. What it publishes is: linear audio (8 to 32 bits, three-byte words, floats) as peak, RMS and spectrum from the top sixteen bits of each sample; DoP (told by its markers) and native DSD (`DSD_U8`, `DSD_U16`, `DSD_U32`) as a density level, with an empty spectrum. A format the tap does not read passes unmeasured. The library also offers the same measuring as an ALSA scope (`pcm_scope_type.glasstap`) for a `meter` PCM, with the FIFO keys below. `scripts/tap_exact.sh` plays raw frames of each format through the PCM into a file and proves the bytes.

The ring is a file `/dev/shm/glasstap.<tag>.<pid>.<n>`, one per writer (`n` counts the writers a process made); a reader takes the one written most recently and treats one not written for three seconds as left behind by a player that stopped. A writer removes its file when its stream closes. All values are little-endian. The header is 256 bytes: the magic `GLASSTAP` (8), version (u32, 1), header size (u32), sample rate (u32), channels (u32, 1 or 2), FFT size (u32), bins per channel (u32, half the FFT size), slot count (u32), slot size (u32), writer pid (u32), hop (u32), then at offset 48 the sequence of the last slot published (u64) and at 56 the monotonic time it was published in nanoseconds (u64); a writer stores those two last. Slot `seq` lives at `256 + (seq mod slots) * slot size` and holds: the sequence (u64), the time (u64), the frames seen so far (u64), the peak of each of two channels (f32, linear, 1.0 full scale), the RMS of each (f32), the spectrum of each (bins f32, the amplitude at each FFT bin from 0 Hz up to just under half the rate, a full-scale sine reading 1.0 at its bin), and the sequence again. The head sequence carries its top bit while the slot is being written; a reader whose head, tail and expected sequence disagree caught a write in flight and reads again. A mono stream is published as two equal channels. A DSD-over-PCM stream is measured by bit density and published with an empty spectrum.

The PCM's and the scope's configuration keys are `fft_size` (default 2048, 64 through 32768, rounded up to a power of two), `hop` (default half the FFT size), `slots` (default 64) and `ring` (the tag in the file name, default `glasstap`); the scope also takes, for the two FIFOs peppyalsa wrote, `meter` and `spectrum` (paths; none by default), `meter_max`, `spectrum_max`, `spectrum_size`, `decay_ms`, `logarithmic_frequency`, `logarithmic_amplitude` and `smoothing_factor` with peppyalsa's meanings. The FIFO records are the same as peppyalsa's: two little-endian u16 levels, and `spectrum_size` little-endian i32 values. `tapdump [seconds]` prints the live ring.

## The channel

The plugin serves a local socket, `/tmp/glass_channel`, and the launcher names it to the display in `GLASS_CHANNEL`; without the variable the display looks at that path, and without the socket it asks the player itself over HTTP once a second. Each line on the socket is one JSON object in UTF-8, ended by a newline. A display that connects hears `{"kind":"hello","protocol":1,"plugin":"<version>"}`, then `{"kind":"state","state":{...}}` with the player's state as the player pushes it (the object the player answers `getState` with), then `{"kind":"infinity","on":true}` or `false`; every later change of the state or of infinity playback follows as it happens, and the display moves the position on from the last state's `seek` by the time since. Lines of other kinds are ignored, so the plugin may say more than a display reads. The display sends `{"kind":"command","name":"<name>"}` with a `"value"` where the command takes one: `play`, `pause`, `toggle`, `stop`, `next`, `previous`, `seek` (seconds), `volume` (0 to 100, or `+`, `-`, `mute`, `unmute`, `toggle`), `random` (true or false) and `repeat` (`off`, `all`, `single`); the plugin runs it through the player, and the state that follows comes back down the channel. The socket file belongs to the plugin's user, which the display runs as; no other user can connect. When the plugin restarts, the display connects again within two seconds; while the socket is gone it asks the player as before.

## Out of this contract

Peppy OS, the rescaler, and the legacy bookworm meter and spectrum plugins are not part of Glass.
