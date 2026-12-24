# Screen power

The player's own screen can be switched off and on, and a backlight's brightness set, while Glass or glass-evo draws on it: from the Manager's Screen tab, from an IR remote, from a script, or from Home Assistant. With glass-evo holding the screen there is no Touch Display plugin to do it, and this is what takes its place.

## What off means

Off is a real switch wherever the panel has one, and the display says which it used:

| Means | Where | What happens |
| --- | --- | --- |
| `backlight` | A panel with a backlight the kernel lists, such as the official Raspberry Pi touch displays | The backlight is put out through its own file. The panel is dark and draws no backlight power. |
| `dpms` | A screen the display draws on itself (KMS/DRM), or an X server | The connector's power state is set off through the card the display draws on, or X's screen saver is forced off. An HDMI screen goes to standby. |
| `dark` | Anything else | Nothing here can switch this panel. The display shows black and stops drawing, and the Manager says so: the panel is dark, not off. |

The backlight comes first where there is one, the power state second, black last. While the panel is off the display draws nothing, so the player does less work; a touch on the panel, the Manager, or the endpoint brings it back, and the next frame is drawn whole.

Off holds through playback. Music starting does not wake a panel that was switched off by hand; only the Manager, the endpoint or a touch does. A look of glass-evo that goes black after its idle minutes switches the panel off the same way, and its own waking, music or a touch, switches it back on; a panel switched off by hand stays off until a hand or the endpoint says otherwise.

The state survives a restart of the display: the plugin holds what was asked and tells a display that starts anew. A reboot of the player starts with the panel on, and with the dim on and the player standing still it dims to the brightness when idle after the same delay as after a stop.

The player's own screen alone is switched. A remote display, the Face tab and Anymote are never touched.

## The Manager

<p align="center"><img src="images/manager-screen-power.png" width="720" alt="The Screen tab: the panel on, Switch off and Switch on, the brightness slider"></p>

The Screen tab shows the panel's state and the means, with Switch off and Switch on, and a brightness slider where the panel has a backlight. The row is there while a display is on the screen; with the kiosk on the screen the panel is the kiosk's to switch, and the tab says so.

Under it, where the panel has a backlight, **Dim while nothing plays**, off unless turned on, with a second slider, **Brightness when idle**. On, the backlight goes to that level at the moment the clock comes after a stop, at once or after the persist period as the look's "When the player stops" says, and back to the brightness above when playback begins, each over a second rather than in a jump. The brightness slider is the brightness at play, the user's own: it reads "Brightness at play" while the switch is on and keeps its value while the panel is dimmed, so the two sliders are independent; the backlight as it is at the moment is in the Status tab's Panel row. A panel whose brightness was never set on the tab stands at the user's liking already, and that brightness is kept as the brightness at play the first time the panel dims. Dragging the slider while the panel is dimmed brightens the panel until the next stop. The Status tab's Panel row says "dims to", the level and "while the player stands still" when the switch is on, and "dimmed to" with the level while it is, and Find a problem, asked about the screen, the meters or the face, notes a dimmed panel with both levels so it is not taken for a fault.

<p align="center"><img src="images/status-screen-rows.png" width="720" alt="The Status tab's screen rows: the backlight, the panel on with its brightness, the album art blurred behind a smaller theme"></p>

The Status tab's screen rows say the same in one line, on or off and by what means, with a backlight's brightness. Find a problem on that tab, asked about the screen or about meters that never appear, names a panel that was switched off and where to switch it on, and a panel that was asked off where nothing could switch it.

## The endpoint

The plugin registers Volumio's REST endpoint `glass_screen`. The state:

```sh
curl 'http://player.local:3000/api/v1/pluginEndpoint?endpoint=glass_screen'
```

answers, inside Volumio's `{ "success": true, "data": ... }`:

```json
{ "power": "on", "by": "backlight", "brightness": 200, "maxBrightness": 255, "backlight": true, "ours": true, "display": true, "reported": true,
  "idle": { "on": false, "level": null, "bright": 200, "dimmed": false } }
```

`power` is `on` or `off`; `by` the means above, empty until the display has switched it once; `brightness` and `maxBrightness` the backlight's, null without one; `ours` whether the screen is the display's own; `display` whether a display is on the screen now; `reported` whether the display has answered yet; `idle` the dim while nothing plays: the switch, the brightness when idle, the brightness at play, and whether the panel is dimmed now.

To switch:

```sh
curl -s -X POST -H 'Content-Type: application/json' \
  -d '{"endpoint":"glass_screen","data":{"power":"toggle"}}' \
  http://player.local:3000/api/v1/pluginEndpoint
```

`power` is `on`, `off` or `toggle`. A brightness, up to `maxBrightness`:

```sh
curl -s -X POST -H 'Content-Type: application/json' \
  -d '{"endpoint":"glass_screen","data":{"brightness":120}}' \
  http://player.local:3000/api/v1/pluginEndpoint
```

A brightness may come with `fade`, the milliseconds the backlight takes to get there from where it stands, up to a minute; without it the brightness is set at once. The display steps the backlight a level a frame and reports the state once it has arrived. The dim while nothing plays and the return to the brightness at play fade over a second; the slider on the Screen tab sets at once.

```sh
curl -s -X POST -H 'Content-Type: application/json' \
  -d '{"endpoint":"glass_screen","data":{"brightness":120,"fade":2000}}' \
  http://player.local:3000/api/v1/pluginEndpoint
```

The dim while nothing plays, the same way: `dim` is `on` or `off` (`true`, `false`, `1` and `0` do too) and `idleBrightness` the brightness when idle, up to `maxBrightness`; either alone or both together:

```sh
curl -s -X POST -H 'Content-Type: application/json' \
  -d '{"endpoint":"glass_screen","data":{"dim":"on","idleBrightness":30}}' \
  http://player.local:3000/api/v1/pluginEndpoint
```

The Manager's own route, `GET` and `POST /api/screen/power` on port 5582, takes the same body and answers the same state; it is on [[Manager-API]].

### An IR remote

With `lirc` and `irexec` on the player, one button toggles the panel. In `~/.lircrc` (or `/etc/lirc/irexec.lircrc`):

```text
begin
    prog = irexec
    button = KEY_POWER
    config = curl -s -X POST -H 'Content-Type: application/json' -d '{"endpoint":"glass_screen","data":{"power":"toggle"}}' http://localhost:3000/api/v1/pluginEndpoint
end
```

A script that also switches USB ports, with `uhubctl` or anything else, calls the endpoint for the panel and does the rest itself, as it did with `xset` before.

### Home Assistant

```yaml
rest_command:
  glass_screen_off:
    url: http://player.local:3000/api/v1/pluginEndpoint
    method: post
    content_type: application/json
    payload: '{"endpoint":"glass_screen","data":{"power":"off"}}'
  glass_screen_on:
    url: http://player.local:3000/api/v1/pluginEndpoint
    method: post
    content_type: application/json
    payload: '{"endpoint":"glass_screen","data":{"power":"on"}}'
```

A `rest` sensor on `http://player.local:3000/api/v1/pluginEndpoint?endpoint=glass_screen` with `value_template: "{{ value_json.data.power }}"` reads the state.

## Where it has run

Switching off and on has been run on a Raspberry Pi 5 with the official Touch Display 2, where the backlight is the means, and on x86 with an X server, where X's screen saver is. An HDMI screen on a Raspberry Pi, where the connector's power state through the card is the means, and the first Touch Display have not been run here: reports from players that have them are welcome, on the forum or as an issue.

The backlight's files are the kernel's. The Volumio image makes them writable for the player's user; on an image that leaves them to root alone the backlight cannot be switched or set, the display falls back to the next means, and the Manager shows which it used. The rule to add by hand is one line in `/etc/udev/rules.d/97-backlight.rules`:

```text
SUBSYSTEM=="backlight", RUN+="/bin/chmod 0666 /sys/class/backlight/%k/brightness /sys/class/backlight/%k/bl_power"
```
