# 🎨 Dixit: Commands

| Command | Who | Description |
|---|---|---|
| `/game dixit new` | Anyone | Open a room; whoever opens it is the host and joins automatically |
| `/game dixit start` | Host | Start the game, needs 3-8 human players |
| `/game dixit clue <number> <clue>` | Storyteller, during the clue phase | Give a clue (1-50 characters) for that card in your hand, e.g. `/game dixit clue 2 Schrödinger's cat`; same as picking a card in "🃏 My hand" and typing the clue |
| `/game dixit cancel` | Host | Cancel the game (doesn't count toward stats) |
| `/game dixit help` | Anyone | Show the command help |
| `/game meme add <image URL> [name]` | Anyone | Add a meme to this channel's meme library, used by both Dixit and Meme Battle |

No bots: `/game dixit addbot` is rejected.

## Buttons

- Room announcement: "Join", "Leave", "Start"
- Clue, play and vote messages: "🃏 My hand"; only you can see your own hand's images
  - Storyteller during the clue phase: a numbered button for each card; pressing one opens a popup to enter the clue
  - Non-storytellers who still need to play during the play phase: a numbered button for each card; pressing one plays it
  - Otherwise only the images are shown
- Vote message: a numbered button for each card (you can't vote for your own card, and you can change your vote before time runs out)
- Game over: "Play again" (only players from the last game can press it; whoever presses it becomes the new host)

If your hand menu has expired (a new round started), just press "🃏 My hand" again.
