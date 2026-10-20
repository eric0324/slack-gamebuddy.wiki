# 🔎 Deception: Commands

| Command | Who | Description |
|---|---|---|
| `/game deception new` | Anyone | Open a room; whoever opens it is the host and joins automatically |
| `/game deception start` | Host | Start the game, needs 4-12 human players |
| `/game deception cancel` | Host | Cancel the game and reveal the solution (no stats recorded) |
| `/game deception help` | Anyone | Show the command help |

Deception doesn't support bots; `addbot` and `removebot` are rejected.

## Buttons

- Room announcement: "Join", "Leave", "Start"
- Night (the Murderer's DM): pick 1 of your Means first, then 1 Clue (90 seconds)
- Round panel:
  - "🧪 Place bullet": only shown during the evidence phase, and only the Forensic Scientist can use it. In round 1, pick a tile first and then an option; "↩️ Pick another" goes back to choosing a tile. In rounds 2 and 3, pick the scene tile to replace first, then an option on the new tile
  - "🔍 Solve": once per game for everyone except the Forensic Scientist who still has a badge. Pick a suspect → pick a Means ("↩️ Change suspect") → pick a Clue ("↩️ Change Means"); pressing the Clue submits
  - "🗂️ My role": privately check your role and what that role knows anytime
- Speaking message: "✅ Done" (press when you finish speaking on your turn, 90 seconds) and "🔍 Solve"
- Turnaround (the Murderer's DM): one button for each player who could be the Witness (120 seconds)
- Game over: "Play again" (only players from the last game can press it; whoever presses it becomes the new host, and everyone else presses "Join" again)

Discussion happens by typing in the channel; the system neither reads nor blocks it. Everything else uses buttons.
