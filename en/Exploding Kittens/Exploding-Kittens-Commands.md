# Exploding Kittens: Commands

Type all commands in the channel where you want to play. Invite the bot to the channel first: `/invite @gamebuddy`.

## Slash commands

| Command | Who | When | Description |
|---|---|---|---|
| `/game kittens new` | Anyone | No game in the channel | Open a room |
| `/game kittens addbot [count]` | Host | In the room | Add bots to fill seats (1 if no count is given) |
| `/game kittens removebot [count]` | Host | In the room | Remove bots (most recently added first) |
| `/game kittens start` | Host | In the room, 2-5 players | Start the game |
| `/game kittens cancel` | Host | Any time | Cancel the game |
| `/game kittens help` | Anyone | Any time | Show the command help |

## Buttons

| Button | Where | Who can press |
|---|---|---|
| Join / Leave, Start | Room announcement in the channel | Anyone / host |
| 🃏 My hand | Table message in the channel (the hand menu is visible only to you) | Players in this game (you can only play cards on your turn) |
| 🂠 Draw | Table message in the channel | The player whose turn it is |
| 🚫 Nope | Channel (within 5 seconds after a card is played) | Any player (without a Nope card you only get a notice) |
| Choosing a target, a card to give, where to put the kitten | Visible only to you | The player who needs to choose |
| Play again | Channel (after the game ends) | Any player from the last game |

See [[Exploding Kittens Rules|Exploding-Kittens-Rules]] for the full rules.
