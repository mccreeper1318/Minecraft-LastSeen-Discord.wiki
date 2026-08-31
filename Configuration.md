## Configuration

The default `plugins/LastSeenDiscord/config.yml` is:

```yaml
discord:
  webhook-url: "PUT_DISCORD_WEBHOOK_URL_HERE"
  # Deprecated state from versions through 1.1.0. These values are migrated.
  message-ids: []
  message-id: ""
  header: "**Server Activity Status**"
  include-last-seen-date: false

activity:
  inactive-after-days: 30
  timestamp-source: "LAST_SEEN"

updates:
  interval-minutes: 1440
  update-on-join: true
  update-on-quit: true
  update-on-enable: true
```

| Setting | Default | Description |
|---|---:|---|
| `discord.webhook-url` | placeholder | Official Discord webhook used for the activity messages. |
| `discord.header` | `**Server Activity Status**` | Optional heading placed above the player list. |
| `discord.include-last-seen-date` | `false` | Adds the selected activity date in `YYYY-MM-DD` format to each player. |
| `activity.inactive-after-days` | `30` | Days without activity before a player is inactive. The effective minimum is one day. |
| `activity.timestamp-source` | `LAST_SEEN` | Accepts `LAST_SEEN` or `LAST_LOGIN`; the other timestamp is used as a compatibility fallback. |
| `updates.interval-minutes` | `1440` | Minutes between scheduled syncs. The effective minimum is one minute. |
| `updates.update-on-join` | `true` | Requests a sync when a player joins. |
| `updates.update-on-quit` | `true` | Requests a sync when a player leaves. |
| `updates.update-on-enable` | `true` | Requests a sync when the plugin starts. |

`discord.message-ids` and `discord.message-id` are deprecated migration inputs. New message IDs are not written to `config.yml` in 1.1.1.