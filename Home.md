# Minecraft Discord Activity Tracker

The **Minecraft Discord Activity Tracker** is a Paper server plugin that automatically tracks when players last logged into your server and posts an activity report to Discord. The plugin keeps a single message updated using a Discord webhook, allowing server administrators and communities to easily see which players are currently active and which players have been inactive.

This plugin is designed to be simple, lightweight, and automatic once installed.

---

# Features

## Automatic Player Activity Tracking
The plugin scans the server's known player list and retrieves the last login time for each player. This allows the plugin to determine recent activity even if players are currently offline.

## Active / Inactive Status
Each player is categorized based on their recent activity:

- **Active** – Logged in within the last 30 days  
- **Inactive** – Has not logged in within the last 30 days

This makes it easy to identify inactive players or monitor server engagement.

## Alphabetically Sorted Player List
All usernames are automatically sorted alphabetically before being posted to Discord. This keeps the report organized and easy to read, even on servers with many players.

## Automatic Discord Updates
The plugin posts the activity report to Discord using a webhook and updates the same message automatically.

> The plugin will automatically create new and delete old messages as needed to fit all of the player names on the server.

The update system:
- Creates the message(s) on first run
- Saves the message ID(s)
- Edits the same message(s) on future updates

This prevents spam in your Discord channel and keeps all information in one place.

## Multi-Message Support for Large Servers
If your report is too long for a single Discord message, the plugin automatically splits it into multiple messages.
This avoids "list truncated due to length" issues and ensures all tracked players can be shown.

## Daily Automatic Updates
By default, the plugin refreshes the activity list **once per day**. This ensures the information remains accurate without sending excessive updates.

## Timestamped Updates
Every Discord report includes a timestamp showing when the data was last refreshed.

Example message format:
```yaml
****Server Activity Status****

Active threshold: past 30 days

Alex (active)
Brianna (inactive)
Kevin (active)

Updated: 2 hours ago
```

## Lightweight and Simple
The plugin runs minimal background tasks and only communicates with Discord during update intervals, making it safe for long-term use on servers of any size.

---

# Requirements

- Paper / Spigot compatible Minecraft server
- A Discord server
- A Discord webhook

---

# Installation

## 1. Install the Plugin
Place the plugin `.jar` file into your server's **plugins** folder.
`/server-folder/plugins/`


Start the server once so the plugin can generate its configuration files.

---

## 2. Create a Discord Webhook

1. Open your **Discord server**
2. Go to **Server Settings**
3. Click **Integrations**
4. Select **Webhooks**
5. Click **New Webhook**
6. Choose the channel where the activity report should appear
7. Copy the **Webhook URL**

---

## 3. Configure the Plugin

Open the generated configuration file:
`plugins/MinecraftDiscordActivity/config.yml`


Paste your Discord webhook URL:

Legacy (older than v.1.0.0):
```yaml
discord:
  webhook-url: "PASTE_WEBHOOK_URL_HERE"
  message-id: ""
  header: "**Server Activity Status**"
  include-last-login-date: false 
```

Leave `message-id` empty the first time the plugin runs. The plugin will automatically fill this value after creating the first Discord message.

> If your server is running version 1.0.0 or newer it will support multi-message ID storage and will use a list of IDs instead of a single `message-id`.

Version 1.0.0 or newer:
```yaml
discord:
  webhook-url: "PUT_DISCORD_WEBHOOK_URL_HERE"
  # Leave this list empty on first run. The plugin will create as many webhook
  # messages as needed to fit the player list and save all message IDs.
  # On future updates, IDs are patched in order, extra IDs are created when needed,
  # and stale IDs are deleted when fewer chunks are required.
  # Backward compatibility: if legacy `message-id` is present, it is migrated into
  # this list on the first sync.
  message-ids: []
  # Legacy single-message setting retained for backward compatibility migration.
  # New installs should leave this blank and use `message-ids` above.
  message-id: ""
  # Optional heading shown above the player list.
  header: "**Server Activity Status**"
  # If true, the plugin appends the last login date to each line.
  include-last-login-date: false
```

## 4. Restart the Server ##
Restart your Minecraft server to apply the configuration.
Once the server starts:
The plugin will scan player activity
A message will appear in the Discord channel
Future updates will automatically edit that message

---

# Configuration #
Example default configuration:
```YAML
discord:
  webhook-url: ""
  message-id: ""
  header: "**Server Activity Status**"
  include-last-login-date: false

updates:
  interval-minutes: 1440
```

****Settings****

****webhook-url****
The Discord webhook used to send updates.
****message-id****
Automatically filled after the plugin posts the first message.
****header****
Custom title shown at the top of the Discord report.
****include-last-login-date****
Optional setting to display exact last login timestamps.
****interval-minutes****
How often the plugin updates the Discord report.
Default: 1440 minutes (once per day).

---

# How the Plugin Determines Activity #

The plugin reads each player's ****last login timestamp**** stored by the server.
Players are classified as:
- Active
> > Logged in within the last 30 days
- Inactive
> > No login within the last 30 days

---

# Permissions #

This plugin ****does not require any special permissions****.
It automatically monitors player activity and posts updates to Discord.

---

# Example Use Cases #

Server administrators use this plugin to:
* Monitor player engagement
* Identify inactive members
* Manage whitelist servers
* Track community participation
* Keep Discord communities informed about server activity

---

# Summary #

Minecraft Discord Activity Tracker provides an automated way to keep your Discord community informed about server activity. By categorizing players as active or inactive and posting updates automatically, it helps server owners manage their communities more effectively while keeping everything organized in a single Discord message.