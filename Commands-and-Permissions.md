## Commands and permission

| Command | Description |
|---|---|
| `/lsd sync` | Queues an immediate Discord synchronization. |
| `/lsd reload` | Reloads `config.yml`, restarts the automatic schedule, and queues a synchronization. |
| `/lsd recover-create confirm` | Clears a durable creation safety block after an administrator inspects the Discord channel. |

The full command name is `/lastseendiscord`. All commands require `lastseendiscord.admin`, which defaults to server operators.