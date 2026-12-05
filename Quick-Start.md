# Quick Start

Glass shows VU meters, spectrum analysers, turntables and cassette decks on a Volumio player's screen, moving with the music. It is a Volumio plugin with a native display: the same themes PeppyMeter Screensaver showed, painted by a program that needs about half the processor time and a tenth of the memory, and fed by an audio tap that measures every source, local files, streams, AirPlay and Spotify alike, without touching the sound.

<p align="center"><img src="images/display-turntable.png" width="720" alt="Glass on a player's screen"></p>

## What you need

| | |
| --- | --- |
| Player | Volumio 4 (Bookworm) on a Raspberry Pi 3, 4, 5 or Zero 2 W, or on a PC. |
| Screen | Any screen the Touch Display plugin drives: DSI, HDMI, or a USB display. On a player with a screen and no kiosk at all Glass draws on the screen itself; the [[Screen]] page has it. A player without a screen can still serve remote displays. |
| Network | The player on the internet for the install: the release comes from GitHub, and the installer brings the libraries the display needs (SDL2, EGL, OpenGL) where the player lacks them. |
| Themes | Bundled with the plugin, and hundreds more in the [[Catalog]]. |

| Device | How it runs |
| --- | --- |
| Raspberry Pi 5 | Every theme at 30 frames a second, spectrum included; the analyser at 60. |
| Raspberry Pi 4 | Every theme at 30 frames a second; a large spectrum at 20; the analyser at 30. |
| Raspberry Pi 3 | 800x480 themes at 20 to 30 frames a second. The analyser is not recommended. |
| Raspberry Pi Zero 2 W | Light themes at 15 to 20 frames a second. The analyser is not recommended. |
| PC (x64) | Everything, with processor time to spare. |

## Install

One line on the player, as the `volumio` user:

```sh
ssh volumio@volumio.local
curl -fsSL https://raw.githubusercontent.com/foonerd/glass/main/get-glass.sh | sh
```

It downloads the latest release (a version after `sh -s --` picks another), hands it to the player's own plugin manager, enables Glass and restarts the player's backend so the audio tap joins the sound path. Before anything is downloaded it asks the player which Volumio it runs, and on another than Volumio 4 it stops there and says which. It stops with a word if Glass is installed already (upgrade from the manager's System tab instead) or if PeppyMeter Screensaver is still enabled (disable it first; Glass takes its themes and settings over). Then go to "First look" below.

### From a zip brought by hand

For a player that cannot reach GitHub, or reaches it too slowly, while another machine can: download the plugin zip, `glass-<version>.zip`, from the [releases page](https://github.com/foonerd/glass/releases) there, copy it to the player's home directory with `scp`, WinSCP or a USB stick, and give it to the same script:

```sh
ssh volumio@volumio.local
curl -fsSL https://raw.githubusercontent.com/foonerd/glass/main/get-glass.sh | sh -s -- --zip glass-<version>.zip
```

The script holds every zip it installs, downloaded or given, to the signature inside it, with the player's own tools and nothing else: every release archive carries `MANIFEST`, each file's digest, and `MANIFEST.sig`, that file's signature made with the project's key; miniunzip unpacks the zip, openssl checks the signature with the public key the script carries, sha256sum holds every file to the manifest, and a file the manifest does not name is refused. A zip that is not the release as published is refused and nothing is installed. Whatever stops the script, it says the cause it found: a player's openssl that cannot make the check, and a place with no room for the zip or for what it unpacks to, are told apart from a zip that is not as published. The zip is unpacked for the check on the player's storage, in `/data/glass-installer`, as the player's plugin manager unpacks one; `/tmp`, which is the player's memory, holds the zip alone. What the script puts on the player for the check is removed when it ends, also when it is cut off. `--check` verifies a zip and installs nothing, with Glass on the player or without. A release before 0.9.23 carries no signature; asked for by its version, it goes in with a warning. Once Glass runs, later releases go in from the Manager's System tab, "Install from a file", the same way (see [[Manager]]); the script is for the first install only.

### By hand, without the script

1. Download the plugin zip, `glass-<version>.zip`, from the [releases page](https://github.com/foonerd/glass/releases), and copy it to the player's home directory, with `scp` or a USB stick. Nothing checks the zip on this route: prefer the one above.
2. Install it from the command line, as the `volumio` user. The zip stays outside the folder it is unpacked into:

```sh
ssh volumio@volumio.local
mkdir glass && cd glass
miniunzip ../glass-<version>.zip
volumio plugin install
```

Answer yes to Volumio's warning about plugins installed by hand. `volumio plugin install` compresses the folder it is run in and moves the result to its staging place; a second zip inside the folder makes that move fail with `mv: target '/tmp/plugins/glass.zip': No such file or directory`, which is why the zip is unpacked from the parent directory.

3. In Volumio, open Settings, Plugins, Installed Plugins, and turn Glass on. If the player asks to restart, restart it: the audio tap joins the sound path at start.

If PeppyMeter Screensaver was installed, Glass takes its themes and settings over, the themes copied into Glass's own folder under Internal Storage with that plugin's folder left as it was, and offers to turn it off. Uninstall it once Glass runs.

## First look

Play something. After the screensaver timeout (sixty seconds by default) the meters appear; a touch or a click on the screen brings Volumio's interface back, and the meters return after the timeout, unless the tap lands on one of the theme's controls while they are on (Interactive controls on the settings page), when it acts on the player instead. Pausing or stopping turns the meters off after the persist time (thirty seconds by default); playing brings them back. On a player with no kiosk, or with glass-evo on the screen, the display stays on the screen and a touch outside a control does nothing: the [[Screen]] page has it.

## Choose a theme

Open the plugin's settings and press "Open the manager here". The [[Manager]] is Glass's own page, served by the player on port 5582 and reachable from any browser on the network at `http://volumio.local:5582/`.

<p align="center"><img src="images/manager-themes.png" width="720" alt="The Manager's Themes tab"></p>

- **Themes** lists what is installed, with a preview of every meter, drawn by the display itself. Put a theme on show, choose which of its meters show and how they rotate, or remove it. Car Dash on the same tab switches between a day theme and a night theme, by the clock or by the sun.
- **Face** shows the player's meters live in the browser, following the theme and the meter the player shows; a button puts them full screen, and a tap on the theme's controls acts on the player. With glass-evo installed it can carry glass-evo's clock and controls over the theme; the Screen tab says when. "Open Anymote" is Anymote, any remote, a remote from anywhere: the same face on a page of its own, `http://<player>.local:5582/anymote`, for any browser: a phone or a tablet keeps it on its home screen as a full-screen app.
- **Catalog** installs themes from the community collection with one press, filtered by your screen's size.
- **Appearance** turns the artist fanart slideshow on for themes that have a place for it, and sets the fonts the text is drawn in, fonts of your own uploaded there among them.
- **Backups** keeps named snapshots of your settings, and moves them between players.
- **Screen** says what the display draws on and whose the screen is, sets rotation, pointer and touch on a screen Glass draws on itself, and, where glass-evo is installed, hands the screen to the Glass interface and back, sets how it looks, and says what the Face tab and Anymote show. The [[Screen]] page has it.
- **Video** shows the picture of a video file the player plays, in the box the theme gives it, with the decoder the player uses and the sound's delay it measures.
- **System** upgrades Glass to the latest release with one press and offers test releases when asked, gets, updates and removes glass-evo, the Glass interface, sets a performance profile for the player, whether a theme's controls act when tapped, whether computers on the network may edit the themes, and what Glass writes to the journal.
- **Remotes** serves the meters to other screens on the network.
- **Status** shows what plays, what is measured, the display's state, and the rest of the player at a glance: theme folders, fonts, the network share, Car Dash, the controls, the performance profile.

## Set it up

The settings page holds what operates the display: the screensaver timeout, the window's position, which display to use, the meter selection and its rotation, the meter's response, the frame rate, rotation of records and reels, scrolling, transitions, and what happens on pause. The [[Settings]] page goes through each.

## A second screen: remote displays

Glass runs as a remote display on any Linux or Windows machine with a screen, a Raspberry Pi on the wall, a laptop, a PC, and on an Android phone or tablet. It shows the player's meters with the player's theme, or with a theme of its own, fed over the network. A remote comes in two flavours: the standalone from Glass's releases, described here, and the bundle from glass-evo's releases, the same display with the Glass interface in it, a clock, a date and a bar of controls; it is installed the same way, and the [[Remotes]] page has both.

Nothing to install on a phone, a tablet or a laptop at hand: [[Anymote]], any remote, a remote from anywhere, is the same face in the browser, `http://<player>.local:5582/anymote`, with the controls.

### On the player

Open the Manager's Remotes tab and turn "Serve remote displays" on. The three ports are pre-filled and can be changed there.

### On the second machine

1. Download the release archive for its processor from the [releases page](https://github.com/foonerd/glass/releases): `glass-<version>-x64.tar.gz` for a PC, `armv8` for a 64 bit Raspberry Pi OS, `armv7` for a 32 bit one.
2. Unpack it and run the installer as the user who will run the display:

```sh
tar xzf glass-<version>-x64.tar.gz
glass-<version>-x64/remote/linux/install.sh
```

It puts `glass` in `~/.local/bin` and two entries in the applications menu: "Glass Remote", the display, and "Glass Remote Settings", its settings page. SDL2 is the one library it needs (`sudo apt install libsdl2-2.0-0`). `install.sh --service` also installs a user service that starts the display with the session and keeps it running, for a screen on the wall.

3. Start "Glass Remote", or from a terminal:

```sh
glass --remote
```

On Windows, download `glass-<version>-windows-x64.zip` instead, unpack it, and run the installer in a PowerShell window:

```powershell
powershell -ExecutionPolicy Bypass -File glass-<version>-windows-x64\remote\windows\install.ps1
```

It puts the display under the user's programs folder and the same two entries in the Start menu, with `-Startup` for a display that starts with the session; nothing else needs installing.

On Android, download `glass-<version>-android.apk` on the device, open it and allow the install; then open Glass Remote and reach its settings page in the phone's browser at `http://127.0.0.1:5583/`.

The first start shows the address of the remote's settings page on the screen, `http://<the machine>:5583/`.

### Configure the remote

Open that page in any browser on the network, or start "Glass Remote Settings".

<p align="center"><img src="images/remote-page.png" width="720" alt="The remote's settings page"></p>

1. **Player.** Press "Find players on the network" and choose the player, or type its name or address and press "Add this player". The remote shows it at once.
2. **Theme.** Follow the player, its theme and meter selection as the player has them, changing when the player's change, and by default the very meter the player shows at each moment; or an own theme from the player's installed themes, with the remote's own choice of meters and rotation; or a theme from a folder on the remote's own machine, or a share mounted there.
3. **Display.** Full screen with the theme fitted to the screen, a window, or a frameless window at a fixed place; the screen to open on, on a machine with several; a frame rate of the remote's own if wanted. On the keyboard, Escape leaves full screen so this page can be used on the same machine, F takes the screen back, Q quits.
4. **Levels.** A gain for this remote's needles and bars, when the theme reads quiet or loud on the second screen, and a spectrum decay of the remote's own when the bars should fall more slowly.
5. **The Glass interface**, on a bundle only: whether this remote shows glass-evo's clock and controls where the player's screen shows them, always, or never.
6. **This remote.** Its name, the page's port, its log level, and the configuration as a file to download, or to upload from another remote.
7. Press Apply. Every change applies while the display runs.

The Status panel at the top of the page says what the remote is doing: the player, the channel, the frames it receives, the theme and the meter on show.

The player's Remotes tab lists the remote with a link back to its settings page. The [[Remotes]] page has the details, the wire and the API.

## Where to go next

| Page | What it covers |
| --- | --- |
| [[Settings]] | Every setting on the plugin's page. |
| [[Manager]] | The manager's tabs and its API. |
| [[Screen]] | The player's screen, and glass-evo, the Glass interface in the kiosk's place. |
| [[Themes]] | What a theme is made of, and how to make one. |
| [[Meters-Reference]] | Every key of `meters.txt`. |
| [[Spectrum]] | Placing a spectrum, the analyser's looks and palettes, the stereo bank behind them. |
| [[Catalog]] | Installing and contributing themes. |
| [[Backups]] | Keeping and moving settings. |
| [[Remotes]] | Remote displays: running one, the settings page, the wire. |
| [[Troubleshooting]] | When something does not look right. |
