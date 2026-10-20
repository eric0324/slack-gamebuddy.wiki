# 🏘️ Machi Koro: Commands

| Command | Who | Description |
|---|---|---|
| `/game machikoro new` | Anyone | Open a room; whoever opens it is the host and joins automatically |
| `/game machikoro addbot [count]` | Host, before start | Add bots to fill seats (1 if no count is given, up to 5 players) |
| `/game machikoro removebot [count]` | Host, before start | Remove bots, starting with the last one added |
| `/game machikoro start` | Host | Start the game, needs 2-5 players |
| `/game machikoro cancel` | Host | Cancel the game (no stats recorded) |
| `/game machikoro help` | Anyone | Show the command help |

## Buttons

- Room announcement: "Join", "Leave", "Start"
- Turn panel:
  - "🏘️ Action": press on your turn to privately see the buttons for the current step; after you press one, the menu changes in place to the next step (60 seconds per turn; on timeout the system finishes your turn without buying)
    - Roll: "Roll 1 die", plus "Roll 2 dice" if you have the Train Station
    - Radio Tower: "Keep" and "Reroll" ("Reroll 1 die" and "Reroll 2 dice" if you have the Train Station)
    - Harbor: "+2 (makes X)" and "No"
    - TV Station: one button per opponent, showing their cash
    - Business Center: pick the establishment you'll give → pick a player → pick their establishment; every step has "No trade"
    - Buy: one "Name (X coins)" button for each establishment and landmark you can afford, plus "Buy nothing"
  - "📋 Towns": privately check everyone's cash, establishments and landmarks anytime
- Game over: "Play again" (only players from the last game can press it; whoever presses it becomes the new host)

There are no typed commands during the game; everything uses buttons.
