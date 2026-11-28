# Updates

## Automatic updates

```yaml
updater:
  enabled: true
  auto-download: true
  notify-admins: true
  url: "https://raw.githubusercontent.com/Obed-source/AdvancedWayPoints/main/update.json"
```

| Option | Default | Description |
|---|---|---|
| `updater.enabled` | `true` | Check for a new version on startup |
| `updater.auto-download` | `true` | Download the new version into the server's `update` folder. It is installed on the next restart |
| `updater.notify-admins` | `true` | Tell players with `wp.admin.update` when they join |
| `updater.url` | GitHub `update.json` | Where the version information is read from |

Downloads are checked against the SHA-256 published in `update.json` before they are saved. The check runs in the background and doesn't slow down startup.

To update by hand, replace the jar in `plugins/` with the one from the [latest release](https://github.com/Obed-source/AdvancedWayPoints/releases/latest) and restart.

## Your files are kept

`config.yml`, `menus.yml`, `sounds.yml` and the language files update themselves when a new version adds options:

- New options are added with their comments.
- Values you already have are never replaced.
- A `.bak` copy of the file is saved before anything changes.

The `config-version` line at the top of each file is used for this. Don't edit it.
