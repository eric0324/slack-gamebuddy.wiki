# Avalon: Commands

Type every command in the channel where you want to play. Invite the bot to the channel first: `/invite @gamebuddy`.

## Slash commands

| Command | Who | When | What it does |
|---|---|---|---|
| `/game avalon new` | Anyone | No game in the channel | Opens a room; whoever opens it is the host and joins automatically |
| `/game avalon addbot [count]` | Host | In the room | Adds bots to fill seats; 1 if no count is given, up to 10 players |
| `/game avalon removebot [count]` | Host | In the room | Removes bots, starting with the last one added |
| `/game avalon start` | Host | In the room, 5-10 players | Starts the game, sends roles by DM and begins the first round |
| `/game avalon next` | Host | During speeches | Skips the current speaker (e.g. someone is away) |
| `/game avalon cancel` | Host | Any time | Cancels the game |
| `/game avalon help` | Anyone | Any time | Shows this command list (only you can see it) |

Type `/game` to see every game you can play.

## Buttons

| Button | Where | Who can press it |
|---|---|---|
| Join / Leave | Room announcement in the channel | Anyone (before the game starts) |
| Start | Room announcement in the channel | Host (needs 5-10 players) |
| End speech | Channel | The current speaker |
| Player buttons / Confirm team | Channel | The leader |
| 👍 Approve / 👎 Reject | Channel | All players |
| ✅ Success / ❌ Fail | DM | Members of this quest's team (good players only get Success) |
| Assassination target | Evil team's private group | The Assassin |
| Play again | Channel (after the game ends) | Any human player from the last game; whoever presses it becomes the new host |

For the full rules, see [[Avalon Rules|Avalon-Rules]].
