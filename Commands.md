# Commands

A leading `.` runs a client command that is **never sent to the server**. A leading `/` sends a server command. Anything else is sent as chat. The legacy `//` prefix still works for client commands.

## Client commands

| Command | Description |
|---|---|
| `.help` | Show every MBC command and open the help website |
| `.esc` | Leave the server but keep the client open (standby mode) |
| `.connect` | Reconnect to the server while in standby |
| `.exit` | Disconnect and close the client |
| `.respawn` | Send a respawn packet after dying |
| `.log on` / `.log off` | Toggle session logging into `log/` |
| `.spam on` / `.spam off` | Toggle auto-spam |
| `.spam rate <n>` | Set the send rate in messages per second |
| `.spam add <message>` / `.spam remove <index>` | Add or remove a spam message |
| `.spam list` / `.spam clear` / `.spam status` | Inspect the spam list |
| `.walk start` / `.walk stop` | Start or stop auto-walk |
| `.walk add <x,y,z>` | Add a waypoint using relative coordinates |
| `.walk list` / `.walk clear` | List or clear waypoints |
| `.eat on` / `.eat off` | Toggle auto-eat on damage |
| `.config <key>` | Read any config value |
| `.config <key> <value>` | Change any config value (for example `.config fast_start true`) |

## Multi-bot commands

Available while `multi_bot_enabled` is on — see [Multi-Bot Mode](Multi-Bot-Mode).

| Command | Description |
|---|---|
| `.status` | Show how many bots are connected |
| `.say <text>` | Broadcast a chat message from every connected bot |
| `.exit` | Disconnect all bots and quit |

## Server commands and chat

- `/list`, `/msg player hello`, `/tp ...` — anything starting with `/` goes to the server as a command
- Plain text is sent as a chat message

## Autocomplete keys

| Key | Action |
|---|---|
| `.` or `/` | Show the grey inline preview |
| `Tab` | Accept the preview; press repeatedly to cycle suggestions |
| `↑` / `↓` | Cycle suggestions; `↑` also browses command history |
| Mouse wheel | Cycle suggestions |
| `Enter` | Send the input |
| `Esc` | Clear the input |
| `Ctrl+C` | Disconnect and exit |
| `Ctrl+D` | Leave the input (also exits while idle) |
