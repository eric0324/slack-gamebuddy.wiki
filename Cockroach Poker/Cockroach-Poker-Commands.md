# Cockroach Poker: Commands

Type all commands in the channel where you want to play. Invite the bot to the channel first: `/invite @gamebuddy`.

## Slash commands

| Command | Who | When | Description |
|---|---|---|---|
| `/game cockroach new` | Anyone | No game in the channel | Open a room |
| `/game cockroach addbot [count]` | Host | In the room | Add bots to fill seats (1 if no count given) |
| `/game cockroach removebot [count]` | Host | In the room | Remove bots, starting with the last one added |
| `/game cockroach start` | Host | In the room, 2-6 players | Start the game |
| `/game cockroach cancel` | Host | Anytime | Cancel the game |
| `/game cockroach help` | Anyone | Anytime | Show the command help |

Everything during the game is done with buttons; there are no typed commands.

## Buttons

| Button | Where | Who can press |
|---|---|---|
| Join / Leave, Start | The room announcement in the channel | Anyone / host |
| 🪳 Play a card | Channel (the card, player and claim menus are only visible to you) | The active player |
| ✅ Yes, a … / ❌ Not a … | Channel | The player holding the card |
| 👀 Peek & pass | Channel (the card you see and the menu are only visible to you) | The player holding the card, only while someone hasn't seen it |
| 📨 Pass it on | Channel (reopens the pass menu) | The player who peeked |
| 🃏 My hand | Channel | Players in this game (only you see the result) |
| Rematch | Channel (after the game ends) | Any player from the last game |

If a menu has expired (for example, the system acted for you after a timeout), pressing it shows "This menu has expired." Just press the button in the channel again.

See the full rules at [[Cockroach Poker Rules|Cockroach-Poker-Rules]].
