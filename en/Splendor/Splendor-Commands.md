# 💍 Splendor: Commands

| Command | Who | Description |
|---|---|---|
| `/game splendor new` | Anyone | Open a room; whoever opens it is the host and joins automatically |
| `/game splendor addbot [count]` | Host, before start | Add bots to fill seats (1 if no count is given, up to 4 players) |
| `/game splendor removebot [count]` | Host, before start | Remove bots, starting with the last one added |
| `/game splendor start` | Host | Start the game, needs 2-4 players |
| `/game splendor cancel` | Host | Cancel the game (no stats recorded) |
| `/game splendor help` | Anyone | Show the command help |

## Buttons

- Room announcement: "Join", "Leave", "Start"
- Turn panel:
  - "💍 Action": press on your turn to privately see the actions you can take right now (90 seconds; skipped if you do nothing). Every submenu has "↩️ Choose another action"
    - "Take 3 different colors": press colors to select them and press again to unselect (selected ones are marked ✅), then press "Confirm: take …"
    - "Take 2 of the same color": only lists colors with 4 or more in the bank
    - "Reserve a card": a face-up card, or "Top of Level 1 deck", "Top of Level 2 deck", "Top of Level 3 deck"
    - "Buy a card": lists the face-up and reserved cards you can afford; each button shows the tokens you'll pay
    - With more than 10 tokens, you get the return menu instead: each press of "Return <color>" returns 1 more, "Reset" starts over, and once you've picked enough press "Confirm: return …" (30 seconds; tokens are returned automatically if you don't confirm)
  - "📜 My status": privately check your score, tokens, bonuses, purchased cards, reserved cards (including blind reserves) and visiting nobles anytime
- Game over: "Play again" (only players from the last game can press it; whoever presses it becomes the new host)

There are no typed commands during the game; everything uses buttons.
