# Tests

`plot::step` is pure, so a display is not required to lock a scene.

Each case under `testdata/frames/` in the glass repo is one recorded step: the `SkinDesc` and `Input` that went in and the `Scene` that came out. The `plot` test `recorded_frames_replay` runs `step` on every `*.json` file there and compares. Pixel comparison of `expose` frames comes after those scene checks are green.

## Recording a frame

On a player with the FIFOs live:

```text
glass --once --headless --record testdata/frames/<name>.json
```

The file is JSON with three keys, `skin`, `input` and `scene`. Name it after what it shows, for example `custom3-quiet.json` or `custom3-loud-left.json`. Commit it with `test:`.

