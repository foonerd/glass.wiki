# Catalog

The Catalog tab of the [[Manager]] installs themes from the community collection, [peppy_templates](https://github.com/foonerd/peppy_templates), with one press. The collection publishes an index of every theme zip it holds, with its size, its kind, a thumbnail and a checksum; the manager reads that index, shows what is installed and what is new, and installs, updates or replaces a theme without the command line.

<p align="center"><img src="images/manager-catalog.png" width="720" alt="The Catalog tab"></p>

## Browsing

| Control | What it does |
| --- | --- |
| Search | Filters by name. |
| Size | The screen size the theme is drawn for. The list starts at the size of the theme on show. |
| Kind | Meter, spectrum, or both (a meter theme with its spectrum twin). |
| State | `absent` (not installed), `installed` (as in the index), `update` (the index has a newer zip), `present` (a folder of that name exists but was not installed from the catalog). |
| Refresh the catalog | Reads the index again. The tab reads it on its own when the one kept is older than ten minutes, and an install whose zip no longer matches the index reads it again before trying once more. |

Each entry shows its thumbnail, its size, its kind, and the folders its zip holds.

## Installing

An install downloads the zip, checks its size and checksum against the index while it arrives, opens it, checks that the folders it holds are the ones the index names, unpacks each into the meter or the spectrum tree through a staging directory that replaces the folder in one step, records the checksum, and draws the theme's previews. The job is followed on the tab while it downloads, checks and unpacks; a failure says why: a checksum that does not match, a zip that is not a theme, a download that did not complete. A zip that changed in the collection since the index was read is downloaded again against the index read afresh.

Installs run one at a time. An installed theme is put on show from the Themes tab.

## Updating

When the collection publishes a newer zip of a theme that is installed, the entry shows `update`; the same press installs it over the old one. A theme edited by hand on the player is `present`, and installing from the catalog replaces it.

## Uploading a theme of your own

The Themes tab takes a zip from the browser, in any of the layouts the catalog accepts: one theme folder, the files at the zip's root, a `templates/` prefix, several folders in one zip, or a meter theme with its spectrum twin. The folder's name is the theme's; when the files sit at the root, the zip's own name is used.

## Contributing

A theme goes into the collection by pull request on [peppy_templates](https://github.com/foonerd/peppy_templates), following the repository's contributing guide: the zip holds one folder named after the theme, with `preview.png` at its top and, for a theme with a spectrum twin, a `templates/<name>/` and a `templates_spectrum/<name>/` folder inside it. The preview is a PNG, the theme's own size or smaller, showing the theme with a track on; a theme with several meters shows them side by side in one picture, as the reference themes `1280x720_glass_analyser` and `1280x720_glass_looks` do. The [[Spectrum]] page says what those two are for. The repository's workflow extracts that preview, writes the entry's README and the index, and makes the thumbnail, and every Glass player sees the new entry on its next look at the catalog. The [[Themes]] page has what a theme is made of.

## Files on the player

| Path | What it is |
| --- | --- |
| `/data/INTERNAL/glass/catalog/index.json` | The index as last read, with the tag the server gave it. |
| `/data/INTERNAL/glass/catalog/installed.json` | What was installed from the catalog, by name and checksum. |
| `/data/INTERNAL/glass/catalog/thumbs/` | Thumbnails as they were looked at. |
| `/data/INTERNAL/glass/catalog/downloads/` | Zips while they install; empty otherwise. |
