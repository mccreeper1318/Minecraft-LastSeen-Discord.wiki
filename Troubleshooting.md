## Recovery and troubleshooting

### Webhook is not configured

Replace the placeholder with the complete webhook URL, save `config.yml`, and run `/lsd reload`.

### Webhook URL is rejected

Copy a standard HTTPS webhook URL directly from Discord. Confirm that it has not been truncated and does not use a proxy or unrelated host.

### The Discord report is temporarily stale

Check the server log for a sanitized HTTP status or retry notice. Temporary failures retry automatically. `/lsd sync` queues another update.

### A tracked Discord page was deleted

Run `/lsd sync`. If Discord confirms that the individual message is missing, the plugin recreates that page and stores its replacement ID.

### Message creation is paused

1. Inspect the Discord channel for a page that may have been created without being tracked.
2. Delete any untracked duplicate page.
3. Fix any reported storage problem.
4. Run `/lsd recover-create confirm`.
5. Run `/lsd sync` if another synchronization was not queued automatically.

The recovery command is refused while a create request is still active.

### `message-state.json` cannot be read

Synchronization stops to prevent duplicates. Stop the server, reconcile the managed Discord messages, and repair, restore, or deliberately remove the invalid file. Restart the server afterward.

### Legacy state migration fails

Fix plugin-directory permissions or free disk space, then restart. Synchronization remains disabled until durable runtime state can be created.

### Atomic replacement or directory synchronization is unsupported

Move the plugin data directory to a filesystem that supports atomic file moves and directory metadata synchronization. The plugin intentionally fails closed on unsupported storage.