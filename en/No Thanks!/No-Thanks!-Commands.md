# No Thanks!: Commands

Type every command in the channel where you want to play. Invite the bot to the channel first: `/invite @gamebuddy`.

## Slash commands

| Command | Who | When | Description |
|---|---|---|---|
| `/game nothanks new` | Anyone | No game in the channel | Open a room |
| `/game nothanks addbot [count]` | Host | In the room | Add bots to fill seats (1 if no count is given) |
| `/game nothanks removebot [count]` | Host | In the room | Remove bots, starting with the last one added |
| `/game nothanks start` | Host | In the room, 3-7 players | Start the game |
| `/game nothanks cancel` | Host | Any time | Cancel the game |
| `/game nothanks help` | Anyone | Any time | Show the command help |

Everything during the game is done with buttons; there are no typed commands.

## Buttons

| Button | Where | Who can press |
|---|---|---|
| Join / Leave, Start | Room post in the channel | Anyone / host |
| 🙅 No thanks! | Table message in the channel | Player whose turn it is (needs chips) |
| ✋ Take | Table message in the channel | Player whose turn it is |
| 👀 My chips | Table message in the channel | Players in this game (only you see the result) |
| Play again | Channel (after the game ends) | Any player from the last game |

Pressing a button on an old table message shows "This button has expired."

For the full rules, see [[No Thanks! rules|No-Thanks!-Rules]].
