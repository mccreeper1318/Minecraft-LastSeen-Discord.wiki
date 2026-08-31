# LastSeenDiscord Wiki

LastSeenDiscord is a Paper plugin that maintains a Discord activity report for every player known to the Minecraft server. Players are sorted alphabetically, classified as active or inactive using a configurable threshold, and divided across as many Discord messages as necessary.

This guide covers LastSeenDiscord **1.1.1**.

## Requirements

- Paper 26.2
- Java 25
- Permission to create a webhook in the destination Discord channel

## Features

- Lists every known player alphabetically as active or inactive.
- Uses either Paper's last-seen or last-login timestamp, with a compatibility fallback.
- Supports a configurable inactivity threshold and optional activity dates.
- Splits large reports across multiple Discord messages without truncating players.
- Synchronizes at a configurable interval and optionally on server enable, player join, and player quit.
- Provides commands for reloading configuration, requesting an immediate sync, and safely recovering ambiguous message creation.
- Recreates an individual tracked message when Discord confirms that message was deleted.
- Coalesces sync requests received while another synchronization is running.
- Uses finite HTTP timeouts and bounded retry delays.
- Stores managed Discord message IDs separately from administrator configuration.