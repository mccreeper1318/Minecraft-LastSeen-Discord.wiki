## Updating from 1.1.0 or earlier

1. Stop the server.
2. Back up `plugins/LastSeenDiscord`, including `config.yml`.
3. Replace the old JAR with `lastseen-discord-1.1.1.jar`.
4. Start the server.
5. Confirm that `message-state.json` was created when the plugin already managed Discord messages.
6. Run `/lsd sync`.
7. Verify that existing Discord messages update instead of being duplicated.

Existing administrator-facing configuration keys remain compatible. Message IDs are migrated out of `config.yml` into runtime state.