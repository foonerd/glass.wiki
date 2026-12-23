# Anymote

Anymote, any remote, a remote from anywhere: the player's meters in any browser, a phone, a tablet, a laptop, a spare screen with a browser on it. Nothing is installed on the device. The page draws the meters itself with the display's own engine, compiled for the browser, from the theme the player shows and the same frames the player's screen and the remote displays receive, so what it shows is what the player shows, and a tap on the theme's controls acts on the player.

The page is served by the player's manager:

```text
http://<player>.local:5582/anymote
```

<p align="center"><img src="images/anymote.png" width="720" alt="Anymote in a browser window: the theme alone, while music plays"></p>

`5582` is the manager's port, the settings page sets another. On a network where `.local` names do not resolve, the player's address serves instead; the Manager's Status tab shows both forms once "Reveal addresses" is pressed. The Manager's Face tab is the same face inside the manager, with an "Open Anymote" button.

## What it shows

The theme on show and the meter the player's own display shows, following both as they change; the levels as they play; the title, artist and album, the time, the format's icon, the volume and the play state, the album art, the artist fanart and the pictures a theme takes from the track's folder, as the theme draws them. The pictures come through the player's manager as the track changes; the theme's own files are kept in the browser, the track's pictures are fetched each time. The theme's pictures and the fonts come from the player the first time and are kept in the browser by checksum, so a second visit fetches only what changed; the built-in fonts are the bulk of it, about 60 MB, brought once.

A tap or a drag on a theme's controls acts on the player as on its own screen: play, pause, stop, next, previous, mute, shuffle, repeat, the volume bar, the progress bar, and the buttons a theme draws of its own. Whether the controls act follows the player's own setting, "Interactive controls" on the settings page and the Manager's System tab; the [[Meters-Reference]] has the theme's keys. A tap elsewhere does nothing.

The page checks that its player is still there. A player whose power went, or whose cable was pulled, says no goodbye, so the player says a word to every page each five seconds, and a page that hears nothing for three such periods says "Waiting for the player" in its state line (the corner's line, which does not show in full screen), takes the player for away, and asks for the player anew every few seconds: it shows the player again within seconds of its return. A page whose stream broke, as when the player is shut down or the plugin restarts, takes the player for away ten seconds later unless the stream is back before. While the player is away nothing plays as far as the page knows: the title, the artwork and the progress go, and where the Glass interface is shown its still screen stands with a small mark, a pulled plug, in the place of the bar's last control, and takes no touch, as on a remote display ([[Remotes]] has the rule). The player, for its part, lets go of a page that takes nothing of what it sends, a phone with its screen locked or a machine that went: it looks at what waits for each page every five seconds, and a page with more than a megabyte waiting, and no less than at the look before, two looks running, is let go. Such a page asks again by itself when it is back; a page that is only slow and catches up is left alone.

Anymote is Glass's picture, not a copy of the player's screen: what a kiosk shows on that screen, Volumio's interface or the Now Playing plugin's screen, does not appear here. When nothing plays and the look names a picture of your own, Anymote shows it behind the clock as the player's screen does, fetched from the player once and kept while the page is open.

## With glass-evo: the Glass interface in a browser

With [glass-evo](https://github.com/foonerd/glass-evo/wiki) on the player Anymote and the Face tab can show more than the theme: glass-evo's face over it, as the player's own screen has it once the screen is handed to glass-evo. While the player stands still the clock and the date stand, with the bar of controls under them; while it plays a touch brings the bar, which leaves again by itself, and More opens its sheet with repeat, random and mute. The look and the sizes are the ones chosen for the player, a touch on a button acts on the player, and the clock tells the time of the device the browser runs on. It is drawn by glass-evo's own code, compiled for the browser, so the page and the screen cannot differ.

<p align="center"><img src="images/anymote-glass-evo.png" width="720" alt="Anymote with the Glass interface over the theme: the player stands still, so the date, a flip clock and the bar of controls show"></p>

Whether the pages carry the face is a setting on the Manager's Screen tab, **The Face tab and Anymote show**:

| Choice | While glass-evo owns the player's screen | While the kiosk owns it |
| --- | --- | --- |
| **the Glass interface while glass-evo holds the player's screen** (as it comes) | the theme with the face over it | the theme alone |
| **the Glass interface, always** | the theme with the face over it | the theme with the face over it |
| **the theme alone** | the theme alone | the theme alone |

On a player whose screen stays with the kiosk, the first and the third choice show the same thing, the theme alone; "the Glass interface, always" is the one that makes a tablet on Anymote a Glass interface by itself. Without glass-evo the setting is not shown and Anymote shows the theme alone. The [[Screen]] page has the setting [in full](Screen#the-face-tab-and-anymote-show).

## Full screen

A browser only takes the whole screen on a touch or a click: no page can open full screen by itself. Three ways, by how well they fit:

- **On a phone or a tablet, keep it as an app.** "Add to Home screen" in the browser's menu (Android Chrome offers "Install"). The icon then opens Anymote full screen, without the browser's bars, every time.
- **On a computer, a kiosk launch.** Chrome, Chromium and Edge start full screen with `--kiosk`, Firefox with `-kiosk`; a shortcut with the line is a one-click display:

  ```text
  chromium --kiosk http://<player>.local:5582/anymote
  msedge --kiosk http://<player>.local:5582/anymote --edge-kiosk-type=fullscreen
  firefox -kiosk http://<player>.local:5582/anymote
  ```

- **On the page, a tap.** The first tap anywhere on the meters takes the screen, as does the "Full screen" button at the top right; Escape gives it back, and the page then leaves it to you until it is opened again.

The page fills the window whatever its size, the theme's shape kept, black around it.

## The movie

When the player plays a video file and the picture is on (the [[Manager]]'s Video tab, **Show the picture of a video file**), Anymote and the Face tab show the film in the theme's box too, as the player's screen does: the browser plays the file itself, muted, laid over the theme where the meter on show gives it its `video.*` box, fitted, stretched or covering as the theme says, and held to the player's position less the sound's delay on the player (the one the display measured, or the one set), so the picture on the phone meets the sound in the room. The player serves the file's bytes to the page and decodes nothing for it. Play, pause and a seek on the player are followed within half a second; a meter change on the page moves the box with it.

What the browser plays by itself is what the page can show: MP4 and WebM files with H.264, VP8, VP9 or AV1 in every browser, HEVC where the device has the block (Safari, and Chrome on such a device); an MKV or AVI file plays in no browser, and the page says so in the corner while the player's own screen shows it. Off, the player serves no file.

A tap in the film's box brings it to the whole stage, the picture kept in proportion with a blurred copy of it behind, the theme and the face hidden under it; the next tap brings the box back. While the film shows, a tap in its box is the film's and not the face's controls'. The player's own screen and the native remotes answer the same tap the same way, each on its own.

## Play here

An extra, off unless the player's [[Manager]] turns it on (System tab, **Play here**): a **Play here** tile in the face's More sheet, beside Mute, plays what the player plays on the device that shows the page, a quarter to half a second behind the room. The tile starts the sound and opens a page over the theme laid out for a hand at arm's length: the device's own volume as a thick slider with a large knob and its number across the left, and one large Stop card at the right (Play while the sound stands); the page leaves by itself eight seconds after the last touch, the sound playing on, and the tile on the sheet wears the accent and says "Playing here" until Stop. The sound is the player's own stream as it is, at its full level before the player's volume control. A **Play here** button at the top of the page, beside Full screen, with a slider of its own, does the same for a look whose bar leaves the screen; the Manager's Face tab has both.

The first tap also unlocks the browser's audio, which a phone allows only on a tap. On a phone the sound goes on with the screen locked, and the lock screen shows the track with a control to stop it. The page says what it is doing in the corner: reaching the player's sound, playing, the player standing still, a DSD stream (which plays on the player only), too many listeners at once (eight), or a sample rate this browser cannot play, which the Manager's rate cap brings down.

The sound travels over the Manager's port only, the one the page already uses; nothing else is opened on the player. A small server on the player starts when the first listener asks and leaves half a minute after the last one. Off, the button is hidden and the player refuses the sound. A remote display ([[Remotes]]) plays the sound too, through its own audio output, from its page or from the face's tile.

The sound follows the player. When the player is switched off, restarts or loses its power, Play here stays on and its button stays in place: the page waits for the player as it does for the picture, and takes up the sound again by itself within seconds of the player's return. Only the player's own switch going off ends it. The player, for its part, lets go of a listener whose device went without a word (a phone out of the network's reach, a laptop asleep) within about half a minute, so none of the eight places is held by a listener that is gone, and the small server leaves when nobody listens. A page that finds the eight places taken says so and stays on: it asks again by itself, a second later, then two, then every four seconds, and plays within seconds of a place coming free.

Volumio has outputs of its own, a **Play here** in its own interface among them, beside Cast and Sonos speakers and multiroom groups. They are another thing than this one. Volumio serves them through a switch that stands above Glass's tap in the player's sound path, and while one of them is on, the sound goes to that output and does not come to the tap: the meters rest on every display, and Glass's Play here has nothing to send. The Manager's Status tab says so on its Player line, and Find a problem names it under both symptoms ([[Troubleshooting]]). With that output off again in Volumio's outputs menu, the meters move and Play here plays.

## On a phone

The page speaks to the player over plain HTTP, and browsers allow a page to keep the screen awake only over HTTPS; the phone's own screen timeout therefore still applies. Set it longer in the phone's display settings while Anymote is the display. Anymote costs the phone what the theme costs: the frame rate on the settings page and the theme's size decide; a large turntable theme at 60 frames a second is the most a phone will be asked, a bar meter at 30 the least.

## Anymote or a remote display

A remote display ([[Remotes]]) is Glass itself running on the machine: full screen from its own start, its own settings page, a theme of its own if wanted, a service that starts with the machine, and the Windows and Android builds. Anymote is the face in a browser: nothing to install, any device, the player's theme only, and a tap on the page or a kiosk launch for the full screen. A machine that will live as a display wants the remote; anything that happens to be at hand wants Anymote. The Glass interface is on both: in Anymote by the setting above, on a remote as the bundle from glass-evo's releases, which the [[Remotes]] page describes.

## Under the hood

The [[Contracts]] page has the module's contract under "The browser face": what the page fetches, what the module reads, the event stream that carries the frames and the player's state, and what a pointer event asks for. The [[Manager-API]] page has the routes: the stream, the module and the page's script, the command, the picture and the fanart set, the page and its manifest. A picture the page cannot fetch is asked for again after ten seconds; a fanart set it cannot fetch shows nothing in the slot.
