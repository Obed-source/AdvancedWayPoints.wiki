# Languages and Messages

Every text players read is in `plugins/AdvancedWayPoints/lang/<language>.yml`: chat messages, help pages, the chat list, menu titles, item names, lore lines and color names.

Included languages:

| Code | Language |
|---|---|
| `en` | English (default and fallback) |
| `es` | Spanish |
| `fr` | French |
| `de` | German |
| `pt` | Portuguese |

Choose one with `language` in `config.yml` and run `/wp restart`.

## Adding a language

1. Copy `lang/en.yml` to a new file, e.g. `lang/it.yml`.
2. Translate the values. Keep the keys and the `{placeholders}` as they are.
3. Set `language: it` in `config.yml` and run `/wp restart`.

Start from a full copy of `en.yml` so no key is missing. If the language file doesn't exist, English is used.

## Formatting

- Color codes: `&a`, `&l`... and hex colors `&#RRGGBB`.
- `{placeholders}` are replaced automatically. Each section lists the ones it supports in a comment.
- `{cmd}` is the configured main command (`waypoints` by default).
- Set a message to `""` to not send it.
- `message-prefix` in `config.yml` is added before every chat message.

## Sections

| Section | Content |
|---|---|
| `messages` | Chat messages (errors, confirmations, costs...) |
| `input` | Texts of anvil, sign, command and chat input |
| `help` | Help pages of `/wp help` and `/wp admin help` |
| `share-request` | The share request with its Accept and Decline buttons |
| `teleport` | Teleport and countdown messages |
| `death` | `death.name`, the name of death waypoints |
| `pages` | Previous / next buttons of chat pages |
| `list` | `/wp list`: header, entries and hover text |
| `placeholders` | Words used by placeholders (mode names, yes / no, free...) |
| `colors` | Names of the colors shown to players |
| `menu` | Titles, item names and lore of every menu |

## Example

Change the text when a waypoint is created and remove the message when the limit is reached:

```yaml
messages:
  created: "&aSaved {icon_color}{icon} {name}&a!"
  limit-reached: ""
```

Menu lore can show costs with `{teleport_price}`, `{share_price}` and `{create_price}`.
