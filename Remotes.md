# Remote displays

A remote display is Glass on another machine, showing a player's meters with the player's theme, fonts and icons, drawn by the same pipeline the player draws with. The player provides five things; the remote brings the rest into a home directory of its own and reads it as it would read the player's.

1. **Frames**: the tap's measurements, one datagram per hop over UDP.
2. **The channel**: the player's state and commands, over TCP, as the local socket carries them.
3. **Configuration and assets**: the meter and spectrum configurations, the theme on show, the fonts and the format icons, over HTTP from the manager.
4. **Artwork**: album art by the player's own URL; artist fanart through the player's endpoint.
5. **A beacon**: how a remote finds a player on the network.

Serving remotes is off until the manager's Remotes tab turns it on; the tab also sets the three ports, pre-filled with 5580 (frames, UDP), 5581 (channel, TCP) and 5579 (beacon, UDP), which must differ from each other and from the manager's port. A change applies at once: the daemon, the channel and the beacon start again on the new ports, and a port something else holds is reported on the tab. In the plugin's configuration these are `remotesEnabled`, `remoteFramesPort`, `remoteChannelPort` and `remoteBeaconPort`. A LAN with no remote carries no frames: frames go only to remotes that subscribed.

A player with no screen of its own, a headless box in a rack, sets its display to "no screen of its own, remote displays only" on the settings page: it opens no window, the tap measures as ever, and the remotes are served. That is PeppyMeter's server mode.

## Running a remote

```text
glass --remote hanger.local            # a player by name or address
glass --remote discover                # listen ten seconds for players' beacons and take the first
glass --remote hanger.local --name Kitchen --cache /var/lib/glass-remote
glass --remote 192.168.1.20 --manager-port 5590   # a player whose manager port was moved
```

A player named by hand is asked, through its manager, which ports it uses, so ports moved on the Remotes tab are found; when the manager does not answer the defaults are used and said. A player found by its beacon carries its ports in the beacon.

On start the remote reads the player's configuration and theme from the manager into `<cache>/<player>/` (`config/meter.txt` and `config/spectrum.txt` pointed into that home, `templates/<theme>/`, `templates_spectrum/<theme>/`, `fonts/`, `format-icons/`, `webfonts/`), each file kept with its checksum so a later start brings only what changed. It then subscribes to the frames, connects to the channel, says who it is, and draws. When the player's theme changes, the channel says so and the remote starts itself again with the new theme. A touch on a remote plays or pauses the player. `--cache` defaults to `$XDG_CACHE_HOME/glass-remote` or `~/.cache/glass-remote`.

Every other switch of `glass` applies: `--headless`, `--output`, `--fps`, `--meter`, `--theme` (a theme the remote has in its home).

## The manager's Remotes tab

Lists the remotes connected to the channel (name, address, release, screen, since when) and those receiving frames (with the count sent), the ports, and whether the frames daemon runs.

## The wire, protocol 1

All integers little-endian.

### Frame packet (UDP, player to remote)

One per hop, at most 60 a second; when hops come faster they are merged by maximum, as the display merges the hops between two of its frames.

| Offset | Type | Field |
| --- | --- | --- |
| 0 | u32 | magic `GLSF` |
| 4 | u8 | protocol, 1 |
| 5 | u8 | flags: bit 0, one-bit audio (the bins are density levels) |
| 6 | u16 | N, the number of bins |
| 8 | u32 | seq, wrapping |
| 12 | u64 | the player's monotonic time, ns |
| 20 | u32 | rate, Hz |
| 24 | u8 | channels |
| 25 | u8 | reserved |
| 26 | u16 | frames in the hop |
| 28 | f32 ×2 | peak left, right (1.0 full scale) |
| 36 | f32 ×2 | RMS left, right |
| 44 | u8 ×N | the two channels' average spectrum: 255 full scale, one step a quarter decibel down, 0 quieter than 63.75 dB down |

N is 1024 for the tap's 2048-point FFT: 1068 bytes, one datagram inside an Ethernet frame. The peaks and RMS, which the needles follow, travel exact; the bins' quarter-decibel steps are finer than a pixel on any bar under 240 pixels per 60 dB. A remote takes a packet as a frame whose two spectra are that average, which is what the display mixes them to.

When the player's ring goes quiet the daemon sends one frame of silence; a remote that hears nothing for half a second shows silence anyway.

### Subscribe (UDP, remote to player, to the frames port)

JSON, every five seconds: `{"glass":"subscribe","protocol":1,"id":"<stable id>","name":"<shown name>","release":"0.7.0"}`. Frames go to the datagram's source address until fifteen seconds pass without one. A datagram from any other address than the player's is ignored by the remote.

### Beacon (UDP broadcast to the beacon port, from the player)

JSON, every five seconds and when the configuration changes, to the network broadcast address and to each interface's own:

```json
{"glass":"player","protocol":1,"name":"hanger","host":"hanger.local",
 "frames_port":5580,"channel_port":5581,"manager_port":5582,"player_port":3000,
 "release":"0.7.0","config":"9746a5ec","theme":"1280x720_custom_3","meter":"random"}
```

A remote talks to the address the beacon came from. A beacon with another protocol is not a player of this build.

### The channel over TCP

The [[Contracts]] page's channel, line for line, on the channel port. Two lines are added. Up, once after connecting, from a remote:

```json
{"kind":"hello","remote":{"id":"kitchen-pi","name":"Kitchen","release":"0.7.0","screen":[1280,720]}}
```

Down, when the configuration changes:

```json
{"kind":"config","version":"9746a5ec","theme":"1280x720_custom_3","meter":"random"}
```

### HTTP, from the manager

| Route | What it gives |
| --- | --- |
| `GET /api/remote/status` | The ports, the beacon as it is sent, the frames daemon's subscribers, the remotes on the channel, any problem the daemon or the channel reported, whether the player is headless. |
| `GET /api/remote/settings`, `POST /api/remote/settings` | `enabled`, `framesPort`, `channelPort`, `beaconPort` (and the manager's port, read-only). A post applies at once; `GLASS.MANAGER_RM_PORTS_INVALID` or `GLASS.MANAGER_RM_PORTS_CLASH` when refused. |
| `GET /api/remote/config` | `version`, `release`, `theme`, `meter`, `files.meter` and `files.spectrum` (the configuration texts), `assets.fonts` and `assets.icons` (name, sha256, bytes), `webfonts` (the Lato files the configuration names, served by the player's own web server under `/app/themes/volumio3/assets/variants/volumio/fonts/`). |
| `GET /api/remote/asset/font/:name`, `GET /api/remote/asset/icon/:name` | One of the plugin's fonts or format icons. |
| `GET /api/themes/:folder/files` | The theme's files with checksums, and its spectrum twin's under `spectrum`. |
| `GET /api/themes/:folder/file?tree=templates\|templates_spectrum&path=…` | One file of the theme, only from inside it. |

## On the player

`glass-serve` is the frames daemon, started by the plugin as the player's user: `glass-serve --port 5580 --rate 60 --status /tmp/glass_serve.json`. It reads the live ring the way the display does, keeps the subscriber table, sends the frames, and writes its subscribers and the ring's state to the status file every two seconds. The plugin starts it again five seconds after it leaves.

## What is not there yet

Vinyl and folder pictures from the album folder, and a theme assigned per remote from the manager, come with 0.7.1. Windows and Android builds come after.
