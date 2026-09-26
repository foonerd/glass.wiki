# Logging

Glass has no debug levels to switch on. Everything it does is said once, in plain lines, in the player's journal; the [[Manager]]'s Status tab shows the state of the moment; and the display itself can be run by hand to look at a theme or a frame.

## The journal

The plugin and the display write to the player's journal under the `volumio` unit. Follow it live:

```sh
journalctl -u volumio -f | grep -i glass
```

Or the last hour:

```sh
journalctl -u volumio --since "1 hour ago" | grep -i glass
```

| Prefix | Who writes it |
| --- | --- |
| `glass:` | The plugin: starting and stopping the display, the audio path, the channel, the remotes, the manager, upgrades. |
| `glass-launcher:` | The launcher script, when the display cannot be started at all. |
| `glass: frame.rate=...`, `glass: meter=...`, `glass: leaving (...)` | The display: what it draws, each meter it moves to, and why it left. |
| `glass: channel: ...` | The channel between the player and the displays: connections, hellos from remotes. |
| `glass: glass-serve: ...` | The frames daemon: its ring, its port, its subscribers. |
| `glass: remotes: ...` | Serving remotes: the daemon and the channel starting, stopping or failing. |
| `glass: upgrade: ...` | An upgrade or rollback, step by step. |

## What the display says

At start:

```text
glass: frame.rate=30 size=1280x720 theme=/data/INTERNAL/glass/templates/1280x720_MyDeck meter=Studer A810 threads=4 as needed
glass: fonts loaded 5 of 5
glass: renderer opengl on x11
glass: channel /tmp/glass_channel
```

While it runs, each meter it moves to (`glass: meter=...`) and, when it leaves, why: `window closed`, `touched`, `run flag removed` (the plugin told it to stop), `snapshots done`, or on a remote `the player's configuration changed` and `settings changed`.

## Where each frame's time goes

With `GLASS_PROFILE` set in the display's environment, the display prints one line every sixty frames with the frames a second achieved, how many threads painted, what share of the screen was repainted in how many boxes, and the time spent polling, stepping, painting and showing, and a second line with the memory kept for the meter and the memory moving with it. To see it, run the display by hand as the player's user with the plugin's display stopped:

```sh
sudo -u volumio DISPLAY=:0 GLASS_PROFILE=1 /data/plugins/user_interface/glass/bin/arm/glass
```

Use the folder for your player's processor: `arm` or `armv7` for a 32 bit system, `armv8` for a 64 bit one, `x64` for a PC.

## Looking at a theme without the player

The same binary reviews themes without touching the player's configuration:

| Command | What it does |
| --- | --- |
| `glass --list` | The installed themes and their meters. |
| `glass --once --headless --print` | One frame from the live measurements, with the levels printed. |
| `glass --once --headless --output frame.png` | That frame as a picture. |
| `glass --headless --snapshot out --theme 1280x720_MyDeck --settle 2` | Every meter of the theme as a picture, after two seconds each; `--thumb 320` adds thumbnails. This is how the Manager draws its previews. |
| `glass --once --headless --record step.json` | The theme, the input and the scene of one frame as JSON, for a bug report about drawing. |
| `glass --theme ... --meter ... --fps 30` | The meter on screen with those values instead of the configuration's. |

The [[Tests]] page has the workflow the project uses with these.

## The Status tab and its API

The Status tab is the same information a script can read from the manager: `GET http://<player>:5582/api/status` answers with the version, the display's state, the theme on show, the player's state and whether it is measured, the rings, the channel's displays, the remotes and the catalog. `GET /api/remote/status` has the remotes in detail. The [[Manager]] page lists every route.

## A remote display

A remote prints the same lines to its own standard output: what it synced from the player, the frames port and the channel, and why it started its session again. Its settings page's Status panel shows the frames a second it receives and whether the channel is up. A remote installed as a user service writes to the user's journal:

```sh
journalctl --user -u glass-remote -f
```
