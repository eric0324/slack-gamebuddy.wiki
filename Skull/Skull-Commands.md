# Skull: Commands

Type all commands in the channel where you want to play. Invite the bot to the channel first: `/invite @gamebuddy`.

## Slash commands

| Command | Who | When | Description |
|---|---|---|---|
| `/game skull new` | Anyone | No game in the channel | Open a room |
| `/game skull addbot [count]` | Host | In the room | Add bots to fill seats (defaults to 1) |
| `/game skull removebot [count]` | Host | In the room | Remove bots, starting with the last one added |
| `/game skull start` | Host | In the room, 3-6 players | Start the game |
| `/game skull cancel` | Host | Any time | Cancel the game |
| `/game skull help` | Anyone | Any time | Show the command help |

Everything during the game is done with buttons; there are no typed commands.

## Buttons

| Button | Where | Who can press |
|---|---|---|
| Join / Leave, Start | Room announcement in the channel | Anyone / host |
| 🃏 Place / 🃏 Place another | Channel (the Rose / Skull menu is only visible to you) | Everyone at the start of a round; after that, the player whose turn it is |
| 📢 Challenge | Channel (the number menu is only visible to you) | The player whose turn it is |
| Numbers, 🙅 Pass | Channel (bidding) | The player whose turn it is |
| Flip someone | Channel (flipping) | The challenger |
| 👀 My discs | Channel | Players in this game (only you see the result) |
| Play again | Channel (after the game) | Any player from the last game |

See [[Skull Rules|Skull-Rules]] for the full rules.
