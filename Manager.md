# The Glass Manager

The manager is a web application the plugin serves on its own port, 5582 unless the settings page says otherwise. It holds everything that manages the display rather than operates it. The settings page opens it in the same window (inside Volumio's iframe page, with its title bar and way back, which is how it is used on the player's own display) or in a tab of its own, and any browser on the network reaches it at `http://<player>.local:5582/`. Like Volumio's own interface it has no login: it is for the network the player is on.

Volumio's interface opens every `openUrl` button in a new tab; the "open here" button therefore uses the interface's `oauth` button type, the one it navigates in place, with the iframe page as its performer URL (the two query parameters it appends are ignored). Inside Volumio's page the manager's inputs take the kiosk's on-screen keyboard through the `volumio-input-focus` and `volumio-keystroke` messages, as the radio plugin's page does.

The port and the address are set on the settings page (`managerPort`, `managerHost` in the plugin's configuration). A new port is taken at once and the buttons follow; a port something else holds is refused and the old one stays. The address is the name the buttons and the status page use: empty is the player's name with `.local`, which mDNS resolves on most networks, or an IP address or host name where `.local` names do not resolve.

The page is `plugin/manager/manage.html`, one file with no framework. It reads the plugin's strings in the interface language through the API, so the manager speaks the languages the plugin does.

<p align="center"><img src="images/manager-themes.png" width="720" alt="The Themes tab"></p>

## What it manages

- **Themes.** Every folder under the meter templates, with the meters it holds and whether a spectrum twin stands beside it. A theme's previews are drawn by the display itself: `glass --headless --snapshot` renders every meter of the theme and `--thumb` a thumbnail of each, one theme at a time, and the pictures are kept under `/data/INTERNAL/glass/previews/<theme>/` until the theme's meters file or the plugin's version changes. A theme can be put on show, given its meter rotation (all meters at random, a list, or one, moving on a timer or with the title), or removed; the last theme stays, and removing the one on show moves the display to another first.
- **Catalog.** The index that peppy_templates publishes (`catalog/index.json`), fetched with its ETag and kept on the player. Entries are browsed by size, kind and state; the size filter starts at the theme on show. An install downloads the zip, checks its size and SHA-256 against the index while it arrives, opens it, checks that the folders it holds are the ones the index names, unpacks each into the meter or spectrum tree through a staging directory that replaces the folder in one rename, records the checksum in `catalog/installed.json`, and draws the previews. A changed zip shows as an update; a folder that exists without a record shows as present.
- **Uploads.** A theme zip sent from the browser installs the same way, in any of the layouts the catalog holds: one folder, files at the zip root, a `templates/` prefix, a bundle of folders, or meter and spectrum twins.
- **Artwork.** The artist fanart settings, and the clearing of the fanart cache. The [[Artwork]] page has where the pictures come from and how to bring your own.
- **Remotes.** Whether this player serves remote displays (off until turned on here), the three ports, pre-filled and applied at once with a port something else holds reported, the frames daemon's state, and the remotes connected: name, address, release, screen, since when, whether frames reach them, and a link to each remote's own settings page, opened in this window. The [[Remotes]] page has the wire and the client.
- **Backups.** The settings backups: create, restore, delete, download as a zip, and upload a zip as a backup (checked the way a restore checks it, and named by its manifest or by the file, with a number when the name is taken). Settings move from one player to another this way. The [[Backups]] page has the detail.

<p align="center"><img src="images/manager-backups.png" width="720" alt="The Backups tab"></p>

- **Catalog, in short.** The [[Catalog]] page has the tab, its filters and what an install checks.

<p align="center"><img src="images/manager-catalog.png" width="720" alt="The Catalog tab"></p>

- **Status.** The plugin's version and binary, whether the display is up, the theme on show and its rotation, the player's state as the channel saw it last and whether what plays is measured (a live ring under `/dev/shm` while the player reports play; none means the source plays below the tap and is heard but not measured), the displays connected to the channel, whether remote displays are served and on which ports and how many receive frames, each ring with its stream and whether it is live, the catalog, the free space in the player's internal storage, and the manager's own address.

- **Upgrades.** The status tab shows the installed version and the latest release on GitHub (checked a minute after the manager starts, once a day after, and on demand; a newer release is announced in the page's header on every tab). When the release is newer, one press upgrades: the plugin zip is downloaded and checked against the digest the release carries, a settings backup named `before-<version>` is written (these automatic backups are kept to the newest five; named backups are never touched), the installed plugin is kept as a zip under `/data/INTERNAL/glass/upgrade/`, the meter and spectrum configurations are snapshotted, the player's own plugin manager replaces the plugin and runs its install script (the settings in `/data/configuration` stay), the configurations go back, and the player's backend restarts so the new code loads. Music keeps playing through the restart. The page follows the job, waits for the new version to answer, and reloads. The kept version can be put back the same way, from the same tab.

<p align="center"><img src="images/manager-status.png" width="720" alt="The Status tab"></p>

Installs, uploads, removals and upgrades run one at a time. Jobs are followed on the page while they download, check and unpack, and a failure says why: a checksum that does not match, a zip that is not a theme, a download that did not complete.

## Files on the player

```text
/data/INTERNAL/glass/
  catalog/index.json      the index as last fetched, with its ETag
  catalog/installed.json  what was installed from the catalog, by name and checksum
  catalog/thumbs/         catalog thumbnails as they were looked at
  catalog/downloads/      zips while they install (empty otherwise)
  previews/<theme>/       <meter>.png and <meter>.thumb.png, with a stamp
  upgrade/latest.json     the latest release as last checked
  upgrade/state.json      the kept version and the last upgrade's outcome
  upgrade/previous-<v>.zip  the plugin as it was before the last upgrade
  upgrade/config/         the meter and spectrum configurations across an upgrade
```

Themes land in the trees the display reads, `base.folder` of the meter and spectrum configurations, `/data/INTERNAL/glass/templates` and `templates_spectrum` by default. Folders and files unpacked by the manager belong to the player's user.

## The API

Every route is under `/api` and answers JSON. An error is `{ "error": "<code>", "message": "..." }` with a 4xx or 5xx status; a code that starts with `GLASS.` is the key of one of the plugin's strings.

| Route | What it does |
| --- | --- |
| `GET /` | The page. |
| `GET /api/i18n?lang=xx` | The plugin's strings in a language, English behind them. |
| `GET /api/status` | The status page's data. |
| `GET /api/themes` | The installed themes: folder, meters, spectra, size, whether on show, preview state (`none`, `stale`, `fresh`, `queued`, `rendering`), the catalog entry it came from. |
| `POST /api/themes/:folder/activate` | Put the theme on show. |
| `DELETE /api/themes/:folder` | Remove the theme from both trees. |
| `GET /api/themes/:folder/previews` | The rendered meters with their picture URLs. |
| `POST /api/themes/:folder/render` | Draw the previews unless fresh; `{ "force": true }` draws again, `{ "wait": true }` answers when done. |
| `GET /api/themes/:folder/preview/:meter[?thumb=1]` | A rendered picture. |
| `GET /api/meter`, `POST /api/meter` | The rotation of the theme on show: `mode` (`random`, `list`, `single`), `names`, `onTitle`, `interval` (15 to 1000 s). |
| `GET /api/catalog` | The catalog with each entry's state (`absent`, `installed`, `update`, `present`); fetches the index when none is kept. |
| `POST /api/catalog/refresh` | Fetch the index again. |
| `GET /api/catalog/thumb/:name` | An entry's thumbnail, cached. |
| `POST /api/catalog/install` | `{ "name": "..." }` starts an install; answers 202 with the job. |
| `POST /api/upload?name=file.zip` | The zip as the request body starts an install; answers 202 with the job. |
| `GET /api/jobs`, `GET /api/jobs/:id` | Jobs: `state` (`queued`, `downloading`, `checking`, `unpacking`, `rendering`, `done`, `failed`), `progress`, `folders`, `error`. |
| `GET /api/artwork`, `POST /api/artwork` | The fanart settings. |
| `POST /api/artwork/clear-cache` | Clear the cached fanart pictures. |
| `GET /api/settings`, `POST /api/settings` | `themeTagRules`, `doNotDeleteThemes`. |
| `GET /api/backups`, `POST /api/backups`, `POST /api/backups/:name/restore`, `DELETE /api/backups/:name` | The settings backups. |
| `GET /api/backups/:name/download` | The backup as `glass-backup-<name>.zip`: `manifest.json`, `config.json`, `peppymeter_config.txt`, `spectrum_config.txt`. |
| `POST /api/backups/upload?name=file.zip` | The zip as the request body becomes a backup; the four files may sit at the zip root or under one folder. Refused with `bad-backup` when they are not all there, or with the plugin's backup error codes when they do not parse. |
| `GET /api/update` | The installed version, the latest release (version, notes, size, digest), whether it is newer, the kept previous version, the last upgrade's outcome. Reads GitHub when the last look is older than a day. |
| `POST /api/update/check` | Read the latest release now. |
| `POST /api/update/install` | Upgrade to the latest release; answers 202 with the job (`downloading`, `verifying`, `backing-up`, `applying`, `restarting`). The backend restarts a few seconds after `restarting`; the job is gone with it, and `GET /api/status` answers with the new version once it is up. |
| `POST /api/update/rollback` | Put the kept previous version back, the same way. |

A folder name is one the display accepts: letters, digits, spaces, dots, underscores, brackets, plus and hyphens, starting with a letter or digit. Anything else is refused with `bad-folder`.

## Theme zips

A zip holds one or more units: a directory with `meters.txt` (installed under `templates/`) or `spectrum.txt` (under `templates_spectrum/`). The unit's folder is the directory's name, or the zip's name when the directory is the zip root or a plain `templates/` or `templates_spectrum/` container. Everything under the unit's directory lands under its folder with paths kept. Entries that leave their directory, symbolic links, directories and `.DS_Store` files are left out; an encrypted or damaged zip is refused. The same rule generates the catalog's index, so the two always agree.
