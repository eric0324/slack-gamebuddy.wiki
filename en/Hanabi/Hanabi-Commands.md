# Hanabi: Commands

Type every command in the channel where you want to play. Invite the bot to the channel first: `/invite @gamebuddy`.

## Slash commands

| Command | Who | When | What it does |
|---|---|---|---|
| `/game hanabi new` | Anyone | No game in the channel | Open a room |
| `/game hanabi start` | Host | Room open, 2-5 players | Start the game |
| `/game hanabi hint @someone red` (or `3`) | Current player | During the game | Give a hint (a backup for the "💡 Give a hint" button), costs 1 hint token; end with a color (red, yellow, green, blue, white) or a number (1-5) |
| `/game hanabi cancel` | Host | Anytime | Cancel the game |
| `/game hanabi help` | Anyone | Anytime | Show the command help |

## Buttons

| Button | Where | Who can press it |
|---|---|---|
| Join / Leave, Start | Room announcement in the channel | Anyone / host |
| 👀 Peek | Channel | Any player (only you see the result) |
| 🗑️ Discards | Channel | Anyone (only you see the result) |
| 💡 Give a hint | Channel (the menus for picking a player and a color or number are only visible to you) | Current player |
| Play #N / Discard #N | Channel | Current player |
| Play again | Channel (after the game ends) | Any player from the last game |

For the full rules, see [[Hanabi Rules|Hanabi-Rules]].
