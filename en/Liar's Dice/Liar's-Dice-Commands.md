# Liar's Dice: Commands

Type every command in the channel where you want to play; nobody else sees the slash command itself. Invite the bot to the channel first: `/invite @gamebuddy`.

## Slash commands

| Command | Who | When | Description |
|---|---|---|---|
| `/game liarsdice new` | Anyone | No game in the channel | Open a room; whoever opens it is the host and joins automatically |
| `/game liarsdice addbot [count]` | Host | In the room | Add bots to fill seats, up to 8 players |
| `/game liarsdice removebot [count]` | Host | In the room | Remove bots |
| `/game liarsdice start` | Host | In the room, 2-8 players | Start the game |
| `/game liarsdice bid <quantity> <face>` | Player whose turn it is | During the game | Bid "there are at least N dice showing X" |
| `/game liarsdice cancel` | Host | Any time | Cancel the game |
| `/game liarsdice help` | Anyone | Any time | Show the command help (only you can see it) |

## Buttons

| Button | Where | Who can press |
|---|---|---|
| Join / Leave | Room post in the channel | Anyone (before the game starts) |
| Start | Room post in the channel | Host (needs 2-8 players) |
| Liar! | Channel | Player whose turn it is (after someone has bid) |
| Play again | Channel (after the game ends) | Any human player from the last game |

For the full rules, see [[Liar's Dice rules|Liar's-Dice-Rules]].
