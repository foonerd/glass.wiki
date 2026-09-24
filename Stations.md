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

## plot

`step(skin, input) -> Scene`. Pure. The scaffold scene carries the skin name, whether levels are present, and the bin count. Angles, bar heights, and layers replace those fields as skins land.

## expose

`raster(scene) -> Frame`. `Frame` is `width`, `height`, and packed RGBA bytes. The scaffold returns an empty frame. One finished frame is the output; a per-bar draw call is not.

## pane

`show(frame)` uploads one frame to the display. `publish(scene)` sends a scene onward. No pixels on the publish path.

## Binaries

`bins/glass` runs poll, then `step`. It calls `raster` and `show` only when a window is open. It calls `publish` only when it is serving a remote.

`bins/glass-remote` runs poll, `step`, `raster`, and `show`.
