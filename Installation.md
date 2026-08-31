## Installation

1. Download `lastseen-discord-1.1.1.jar` and its `.sha256` checksum from the repository's Releases page.
2. Optionally verify the downloaded JAR against the checksum.
3. Stop the Minecraft server.
4. Place the JAR in the server's `plugins` directory.
5. Start the server once to generate `plugins/LastSeenDiscord/config.yml`.
6. Create a Discord webhook for the channel that should contain the activity report.
7. Paste the complete webhook URL into `discord.webhook-url`.
8. Run `/lsd reload` or restart the server.
9. Confirm that the activity report appears in Discord.

Treat the webhook URL like a password. Anyone who has it can post through the webhook. Never publish `config.yml` or include an unredacted webhook URL in a log or support message.

## Creating a Discord webhook

1. Open the Discord server and select the destination channel.
2. Open **Edit Channel**.
3. Select **Integrations**, then **Webhooks**.
4. Create a new webhook and choose the destination channel.
5. Copy the webhook URL into the plugin configuration.

LastSeenDiscord accepts official HTTPS Discord webhook URLs. Non-Discord hosts and proxy webhook URLs are rejected.