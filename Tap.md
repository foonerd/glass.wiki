# The tap

Glass's audio tap, `evotap`, is an ALSA plugin loaded into the player's audio process. Every stream Volumio plays passes through it byte for byte, in the format the player and the output agreed, so PCM, DoP and native DSD stay bit-perfect. On the way the tap measures the stream for the meters and, when asked, shares the stream itself with any process that wants the audio. Nothing in the tap blocks the audio: it copies, hands over, and the player plays on; a reader that falls behind loses what it missed and the player never waits.

The tap publishes through files under `/dev/shm`, one per writing process and per stream. They are shared memory, not disk: any process on the player may read them, in any language, by the layouts below. A file is there under its name while its writer still makes it: the magic, its first eight bytes, is written last, so a reader asks it first and takes a file without it as no ring yet. Glass's display reads the measurement ring; the audio ring is for other plugins and tools.

## In the chain

The tap is a filter PCM (`type evotap`) with a `slave`, placed in Volumio's chain through the plugin contribution API before `softvolume`, so what it sees is the stream at full level, whatever the player's volume. Glass's own snippet is `pcm.Glass` with the tag `ring "glass"`; Spotify and AirPlay name their own PCMs and are tapped the same way. Several tap instances may stand in one chain, each with its own tag, each at the cost of one copy of the frames per transfer and of memory for its stream's buffer on the way to the measuring (a megabyte for most streams, sixteen at the most); another plugin ships the same library under its own folder with its own snippet and tag.

The plugins' contributions are not the head of the chain. Above them Volumio places the switch of its own outputs (`pcm.volumioMultiRoomServer`, `type volumioswitch`), which reads the name of its target from a file: the player's own output, which leads on to the contributions and so to the tap, or Volumio's stream for a browser, a Cast or Sonos speaker or a multiroom group, which does not. With Volumio's own Play here in a browser on, the switch names the stream, no tap in the chain is handed the sound and no ring is written. The [[Manager]] follows the path as Volumio wrote it, from `pcm.volumio` through each PCM's slave and through the switch's current target, and says where it leads ([[Manager-API]], `soundPath`).

Keys in the PCM node beside `slave`:

| Key | Meaning |
| --- | --- |
| `ring` | The tag in the rings' file names. Letters, digits, `_` and `-`. Default `evotap`. |
| `hop` | Frames between measurements; 0 for the bank's own. |
| `slots` | Hops the measurement ring keeps, 2 to 4096, default 64. |
| `audio` | 0 or 1, default 0: whether the audio ring is written. Off, nothing of it runs. |
| `audio_seconds` | Seconds of the stream the audio ring holds, 1 to 10, default 2. |

## The measurement ring

`/dev/shm/evometer.<tag>.<pid>.<n>`: the peak and RMS of each channel and the spectrum as a bank of bands per channel with its peak hold, one slot per hop, the newest overwriting the oldest. A 256-byte header (magic `EVOMETER`, version 2, sample rate, channels, FFT size, bands, slots, slot size, writer pid, hop, the sequence and time of the last publish) and the slots. A hop is published when its audio is heard, by the delay the PCM says, so the ring keeps step with the sound. One-bit audio (native DSD, DoP) is measured by density: the peak and RMS are levels, the bank is empty, and the slot's flag says so. Where a stream's buffer holds more hops than the tap keeps places for (1024), neighbouring hops are published as one slot, with the highest peak, RMS and bands of them and the latest count of frames, so a slot may stand for more than one hop. The display reads the latest slot at its own frame rate; `evotap-dump [seconds]` prints a line per hop for a look without the display. The layout is in `crates/tap/src/ring.rs`. A ring, a library, a chain or a demand file under the earlier tap's names (`glasstap`, `libglasstap.so`, `type glasstap`, `glasstap.<tag>`, `glasstap.demand`) is still read, loaded or answered for a release window, since an audio process keeps the library it loaded until it reopens its device.

## The audio ring

`/dev/shm/evoaudio.<tag>.<pid>.<n>`, written only when the snippet says `audio 1`, which Glass's own snippet does (the ring is what Play here serves from, see [[Anymote]]): the stream's own bytes, the frames interleaved as ALSA delivers them, at native width. A 256-byte header, little-endian:

| Offset | Field |
| --- | --- |
| 0 | magic `EVOAUDIO` |
| 8 | version, 1 |
| 12 | header size, 256 |
| 16 | sample rate |
| 20 | channels |
| 24 | the ALSA format number (`snd_pcm_format_t`) |
| 28 | bytes per frame, every channel |
| 32 | capacity in bytes, a power of two (64-bit) |
| 40 | writer pid |
| 44 | flags: bit 0 one-bit audio (DSD) |
| 48 | head: bytes written since the ring was made (64-bit, written last) |
| 56 | time of the last write, nanoseconds of the monotonic clock |
| 64 | bytes dropped by the writer (a transfer longer than the ring) |
| 72 | time the ring was made |

The data follows the header: `capacity` bytes, the stream at `head` modulo `capacity`. A reader keeps a cursor, reads the head, copies from the cursor to the head, reads the head again: if the writer has moved more than a capacity past the cursor meanwhile, the copy may hold bytes written over and is discarded, the cursor moves to the head and the gap is counted.

One ring is one stream of one shape. When the player changes format or rate, or closes the stream, the ring goes and a new one is made for the next: a reader whose file is gone has reached the end of a segment and looks for the next ring of its tag. A stream that stands still, paused or waiting, keeps its ring; a reader tells a live ring by its writer's process being alive and its file present.

## evotap-cat

`evotap-cat` streams a live audio ring to standard output, for an encoder, a recorder or a second output:

```
evotap-cat [--tag TAG] [--wait S] [--follow] [--gap silence|skip] [--s32] [--shape]
```

It takes the newest live ring, of `TAG` when given, says the shape on standard error as the segment begins (`ring=`, `pid=`, `rate=`, `channels=`, `format=`, `frame=`, `one_bit=` and `ffmpeg=`, each with its value, the last being ffmpeg's name for the raw bytes where it has one), writes the bytes as they are, puts zeros in place of bytes it lost when it fell behind (`--gap skip` leaves them out), and exits 0 when the segment ends, so a supervisor starts it again with its encoder for the next shape. `--follow` goes on to the next segment instead. `--s32` turns every linear format into S32_LE with the valid bits left-justified, for an encoder that has no name for a 24-bit sample in a four-byte word; one-bit audio passes as it is. `--shape` prints the line and exits. `--wait S` is how long to wait for a ring, 5 seconds unless given, 0 for ever; none in time exits 2.

Two shapes of use:

```
evotap-cat --tag pub --s32 | ffmpeg -f s32le -ar 48000 -ac 2 -i - -c:a libmp3lame -b:a 192k -f mp3 icecast://source:pass@host:8000/mount
evotap-cat --tag pub --follow > /data/INTERNAL/capture.raw
```

The first ends with the segment and is run again by whatever supervises it, with the shape the next segment says. `evotap-cat` and `evotap-dump` ship in the plugin's `bin/<arch>/` and in each release's per-architecture archive beside the library.

## Contract

The rings are a contract: the magic names the layout, the version counts the changes to it, and a reader refuses a version it does not know. Additions come as new versions; nothing within a version moves. The measurement ring is at version 2, the audio ring at version 1.

## A ring removed

Both rings live under `/dev/shm`, which systemd-logind clears of a user's shared memory when that user's last login session ends (its `RemoveIPC` default). A tap running as the `volumio` user, as Soloist and AirPlay do, loses its files at such a logout; MPD runs as its own user and does not. The writer notices within half a second and makes the file again under the same name: the measurement ring with every slot it held, the audio ring with its header and an empty data region, the head going on. The header counts the heals, and the Manager's Audio rings row says so. A reader tells the new file by its inode and opens it afresh; the display's meters pause for a moment, `evotap-cat` ends its segment and begins the next. The plugin writes its demand file again the next time it reads its configuration.

## Getting evotap for another plugin

evotap is released on its own at [github.com/foonerd/evotap](https://github.com/foonerd/evotap): one archive per architecture, `evotap-<version>-<arch>.tar.gz`, with the library, `evotap-cat`, `evotap-dump` and the contract, beside `SHA256SUMS` signed with the evo release key. The repository's README is the contract and says how a plugin ships the library under its own folder with its own snippet and tag. The source stays here, in `crates/tap` and `bins/evotap`. evotap has a version of its own, apart from Glass's: it moves when the tap moves, a Glass release cuts the evotap release when the number is new, and the Glass release notes say which evotap they ship. The library's `evotap_version` symbol and `evotap-cat --version` say which evotap a player has.
