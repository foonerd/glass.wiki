# Tests

`plot::step` is pure, so a display is not required to lock a scene.

Each case under `testdata/frames/` in the glass repo is one recorded step: the `SkinDesc` and `Input` that went in and the `Scene` that came out. The `plot` test `recorded_frames_replay` runs `step` on every `*.json` file there and compares. Pixel comparison of `expose` frames comes after those scene checks are green.

## Recording a frame

On a player with the FIFOs live:

```text
glass --once --headless --record testdata/frames/<name>.json
```

The file is JSON with three keys, `skin`, `input` and `scene`. Name it after what it shows, for example `custom3-quiet.json` or `custom3-loud-left.json`. Commit it with `test:`.

## Profiling

`GLASS_PROFILE=1 glass` prints a line every 60 frames with the average time of one frame's parts in microseconds: the pipe and player poll, the plot step, the raster with its stages (the base copy, the layers under the meters, the meters, the spectrum, the texts, the tonearm and indicators, the foreground and fade), and the upload to the window. Compare runs on the same device, theme and frame rate. A Raspberry Pi 5 with a 32-bit system at 1280 by 720 and 30 frames a second sits near 5 ms a frame and 10 percent of one core.
