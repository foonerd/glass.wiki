# Backups

The Backups tab of the [[Manager]] keeps named snapshots of the settings: everything on the settings page and in the manager, and the two configuration files the display reads. Backups live in the player's internal storage and survive an uninstall and a reinstall of the plugin, so a setup is never lost to an update or an experiment, and a backup moves as a zip from one player to another.

<p align="center"><img src="images/manager-backups.png" width="720" alt="The Backups tab"></p>

## What a backup holds

| File | What it holds |
| --- | --- |
| `config.json` | The plugin's settings: the settings page and the manager's own. |
| `peppymeter_config.txt` | The display's meter configuration: the theme on show, the meter selection, rotation, scrolling, animation, gain. |
| `spectrum_config.txt` | The spectrum configuration. |
| `manifest.json` | The backup's name, when it was made, and by which version. |

Themes are not part of a backup; they live in their own trees and stay through an uninstall when "Do not delete themes" is on.

## Creating, restoring, deleting

Type a name (letters, digits, spaces, dots, hyphens and underscores, up to 64 characters) and press Create. A name already taken is refused; nothing is ever overwritten. Restore checks the manifest and parses all three files before touching anything, so a damaged backup changes nothing; on success the display starts again with the restored settings. Delete removes the backup for good.

## Moving settings between players

Download writes the backup as `glass-backup-<name>.zip`. Upload takes such a zip on another player and keeps it as a backup there, named after its manifest or its file, with a number when the name is taken; the four files may sit at the zip's root or under one folder. Restore it, and the second player has the first one's settings. The theme it names must be installed on the second player too; the [[Catalog]] takes care of that.

## Automatic backups

Every upgrade or rollback of Glass writes a backup named `before-<version>` first. These are kept to the newest five; backups with a name of your own are never touched.

## Where they live

```text
/data/INTERNAL/glass/backups/<name>/
```

The directory is not removed by an uninstall. A backup directory copied to the same place on another player appears in that player's list.
