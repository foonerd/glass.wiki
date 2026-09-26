# Quick Start

Glass shows VU meters, spectrum analysers, turntables and cassette decks on a Volumio player's screen, moving with the music. It is a Volumio plugin with a native display: the same themes PeppyMeter Screensaver showed, painted by a program that needs about half the processor time and a tenth of the memory, and fed by an audio tap that measures every source, local files, streams, AirPlay and Spotify alike, without touching the sound.

<p align="center"><img src="images/display-turntable.png" width="720" alt="Glass on a player's screen"></p>

## What you need

| | |
| --- | --- |
| Player | Volumio 4 (Bookworm) on a Raspberry Pi 3, 4, 5 or Zero 2 W, or on a PC. |
| Screen | Any screen the Touch Display plugin drives: DSI, HDMI, or a USB display. A player without a screen can still serve remote displays. |
| Themes | Bundled with the plugin, and hundreds more in the [[Catalog]]. |

| Device | How it runs |
| --- | --- |
| Raspberry Pi 5 | Every theme at 30 frames a second, spectrum included. |
| Raspberry Pi 4 | Every theme at 30 frames a second; a large spectrum at 20. |
| Raspberry Pi 3 | 800x480 themes at 20 to 30 frames a second. |
| Raspberry Pi Zero 2 W | Light themes at 15 to 20 frames a second. |
| PC (x64) | Everything, with processor time to spare. |

## Install

1. Download the plugin zip, `glass-<version>.zip`, from the [releases page](https://github.com/foonerd/glass/releases).
2. Copy it to the player and install it from the command line, as the `volumio` user:

```sh
ssh volumio@volumio.local
mkdir glass && cd glass
# copy glass-<version>.zip here, with scp or a USB stick, then:
miniunzip glass-<version>.zip
volumio plugin install
```

3. In Volumio, open Settings, Plugins, Installed Plugins, and turn Glass on. If the player asks to restart, restart it: the audio tap joins the sound path at start.

If PeppyMeter Screensaver was installed, Glass takes its themes and settings over and offers to turn it off. Uninstall it once Glass runs.

## First look

Play something. After the screensaver timeout (five seconds by default) the meters appear; a touch or a click on the screen brings Volumio's interface back, and the meters return after the timeout. Pausing turns the meters off; playing brings them back.

## Choose a theme

Open the plugin's settings and press "Open the manager here". The [[Manager]] is Glass's own page, served by the player on port 5582 and reachable from any browser on the network at `http://volumio.local:5582/`.

<p align="center"><img src="images/manager-themes.png" width="720" alt="The Manager's Themes tab"></p>

- **Themes** lists what is installed, with a preview of every meter, drawn by the display itself. Put a theme on show, choose which of its meters show and how they rotate, or remove it.
- **Catalog** installs themes from the community collection with one press, filtered by your screen's size.
- **Artwork** turns the artist fanart slideshow on for themes that have a place for it.
- **Backups** keeps named snapshots of your settings, and moves them between players.
- **Remotes** serves the meters to other screens on the network.
- **Status** shows what plays, what is measured, the display's state, and upgrades Glass to the latest release with one press.

## Set it up

The settings page holds what operates the display: the screensaver timeout, the window's position, which display to use, the meter selection and its rotation, the meter's response, the frame rate, rotation of records and reels, scrolling, transitions, and what happens on pause. The [[Settings]] page goes through each.

## A second screen

Glass runs as a remote display on any Linux machine with a screen: a Raspberry Pi on the wall, a laptop, a PC. It shows the player's meters with the player's theme, or with a theme of its own, fed over the network. Turn serving on in the Manager's Remotes tab, unpack the release archive for the second machine and run its installer; the [[Remotes]] page has the rest.

## Where to go next

| Page | What it covers |
| --- | --- |
| [[Settings]] | Every setting on the plugin's page. |
| [[Manager]] | The manager's tabs and its API. |
| [[Themes]] | What a theme is made of, and how to make one. |
| [[Meters-Reference]] | Every key of `meters.txt`. |
| [[Spectrum]] | Placing a spectrum and styling its bars. |
| [[Catalog]] | Installing and contributing themes. |
| [[Backups]] | Keeping and moving settings. |
| [[Remotes]] | Remote displays: running one, the settings page, the wire. |
| [[Troubleshooting]] | When something does not look right. |
