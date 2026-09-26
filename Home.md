# Glass

Technical notes for [foonerd/glass](https://github.com/foonerd/glass). The agreed design — stations, binaries, and what must stay still — is the blueprint in the [code README](https://github.com/foonerd/glass/blob/main/README.md). This wiki holds the detail under that blueprint.

## Pages

- [[Stations]] — what each crate reads and writes
- [[Contracts]] — FIFO layouts and the player boundary Glass consumes
- [[Tests]] — scene checks that do not need a display
- [[Manager]] — the plugin's web application: themes, catalog, uploads, artwork, backups, status, and its API
- [[Remotes]] — Glass on another machine: the frames over UDP, the channel over TCP, the beacon, and what a remote brings from the player
- [[Standards]] — commit types and version rules
