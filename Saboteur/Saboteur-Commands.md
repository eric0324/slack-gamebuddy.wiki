# ⛏️ Saboteur: Commands

| Command | Who | Description |
|---|---|---|
| `/game saboteur new` | Anyone | Open a room; whoever opens it is the host and joins automatically |
| `/game saboteur addbot [count]` | Host, before start | Add bots to fill seats (1 if no count is given, up to 10 players) |
| `/game saboteur removebot [count]` | Host, before start | Remove bots, starting with the last one added |
| `/game saboteur start` | Host | Start the game, needs 3-10 players |
| `/game saboteur cancel` | Host | Cancel the game (no stats recorded) |
| `/game saboteur help` | Anyone | Show the command list |

## Buttons

- Room announcement: "Join", "Leave", "Start"
- Turn panel:
  - "⛏️ Play": press it on your turn to privately see the cards you can play; pick a card, then a position or target. "↩️ Pick another" takes you back to your hand (60 sec; if you don't play, your first card is discarded automatically)
  - "🎒 My hand": privately check your role, hand, broken tools, Map results, and gold total at any time
- Sharing the gold: when it's your pick, press a gold value button (30 sec; if you don't pick, you automatically take the biggest one)
- Game over: "Play again" (only players from the last game can press it; whoever presses it becomes the new host)

There are no typed commands during the game; everything uses buttons.
