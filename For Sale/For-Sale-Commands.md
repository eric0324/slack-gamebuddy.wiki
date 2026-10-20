# 🏠 For Sale: Commands

| Command | Who | Description |
|---|---|---|
| `/game forsale new` | Anyone | Open a room; whoever opens it is the host and joins automatically |
| `/game forsale addbot [count]` | Host, before start | Add bots to fill seats (1 if no count is given, up to 6 players) |
| `/game forsale removebot [count]` | Host, before start | Remove bots, starting with the last one added |
| `/game forsale start` | Host | Start the game, needs 3-6 players |
| `/game forsale cancel` | Host | Cancel the game (not recorded in stats) |
| `/game forsale help` | Anyone | Show the command help |

## Buttons

- Room announcement: "Join", "Leave", "Start"
- Bidding board (phase 1, 30 seconds; no action counts as a pass):
  - "Bid $X (+1)", "Bid $X (+2)", "Bid $X (+5)": bid the current high plus $1,000 / $2,000 / $5,000. All three are always shown; if you can't afford it, only you see "You don't have enough coins. The most you can bid is $X."
  - "🔢 Other amount": privately lists every amount you can afford, plus "🙅 Pass"
  - "🙅 Pass": take the lowest property on the table and get half your bid back
- Selling board (phase 2, 45 seconds; if you don't pick, your lowest is played):
  - "🏠 Choose property": privately see all your properties and pick one to sell; you can change it before the reveal
- Both boards have "💰 My status": privately check your coins, your bid this round, your properties, the checks you've won and their total at any time
- Game over: "Play again" (only players from the last game can press it; whoever presses it becomes the new host)

There are no typed commands during the game; everything uses buttons.
