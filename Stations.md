# Stations

The code lives under `crates/` and `bins/` in the glass repository. Dependencies point along the line only.

## lead

Shared types. No I/O.

| Type | Contents |
| --- | --- |
| `Levels` | `left`, `right`, `mono` as `f32` |
| `Bins` | Latest spectrum frame, `values: Vec<f32>` |
| `Metadata` | `title`, `artist`, `album` |
| `Input` | One snapshot: levels, bins, metadata |
| `SkinDesc` | Skin name and, later, geometry and asset names. No pixels. |

## intake

`Source::poll` returns one `Input`. `IdleSource` returns the default snapshot until a FIFO or UDP source exists.

The player binary polls the local FIFO and player events. `glass-remote` polls UDP. Both implement `Source`.

`PipeSource` fills `Input.metadata` with the player's title, artist and album. It asks the player once a second over HTTP (`/api/v1/getState` on localhost) and reuses the answer for the frames in between. `PipeSource::without_player()` never asks, for tests and recordings on a host without a player.

## plot

`step(skin, input) -> Scene`. Pure. `left` and `right` are fractions of `meter_max`. Each bar is a fraction of `spectrum_max`. Both are clamped to 0..1.

## expose

`raster(scene) -> Frame`. `Frame` is `width`, `height`, and packed RGBA bytes. The scaffold returns an empty frame. One finished frame is the output; a per-bar draw call is not.

## pane

`Surface::open` starts SDL2 and opens one window when `DISPLAY` is set. `plugin/run_glass.sh` exports `SDL_VIDEODRIVER=x11` when the X socket exists, and on x64 sets `SDL_RENDER_DRIVER=x11`, `SDL_FRAMEBUFFER_ACCELERATION=0`, and `_X11_NO_MITSHM=1` before exec. `Surface::show` uploads one RGBA frame. `--headless` does not open the window and does not raster, unless `--output` is also set. `write_ppm` writes that same frame as an RGB PPM. `publish(scene)` sends a scene onward. No pixels on the publish path.

## Binaries

`bins/glass` runs poll, then `step`. It rasters when a window is open or `--output` is set. It calls `publish` only when it is serving a remote.

`bins/glass-remote` runs poll, `step`, and `raster`. It does not open a window.
