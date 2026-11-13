# In Sync: Commands

Type every command in the channel where you want to play. Invite the bot to the channel first: `/invite @gamebuddy`.

## Slash commands

| Command | Who | When | What it does |
|---|---|---|---|
| `/game sync new` | Anyone | No game in the channel | Open a room |
| `/game sync start` | Host | In the room, 2-8 players | Start the game |
| `/game sync theme <theme>` | Host | Within 30 seconds of starting | Pick the theme, e.g. `theme Food & Drink` (case doesn't matter), same as pressing a theme button |
| `/game sync pick <number>` | Players in this game | While answering | Pick an option by number (starting at 1), same as pressing an option button; no changes once you pick |
| `/game sync cancel` | Host | Any time | Cancel the game |
| `/game sync help` | Anyone | Any time | Show the command help |

## Buttons

| Button | Where | Who can press |
|---|---|---|
| Join / Leave, Start | The room post in the channel | Anyone / host |
| Theme buttons | The channel (after the game starts) | Host |
| Option buttons | The question message in the channel | Players in this game |
| Play again | The channel (after the game ends) | Any player from the last game |

For the full rules, see [[In Sync Rules|In-Sync-Rules]].
