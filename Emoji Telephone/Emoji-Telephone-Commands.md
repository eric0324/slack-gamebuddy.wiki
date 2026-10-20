# 🔗 Emoji Telephone: Commands

| Command | Who | Description |
|---|---|---|
| `/game emoji new` | Anyone | Open a room; whoever opens it is the host and joins automatically |
| `/game emoji start` | Host | Start the game, needs 4-10 human players |
| `/game emoji send <answer>` | Players who need to answer this step | Submit an answer, same as pressing "✍️ Answer"; 🎨 steps take emoji only (up to 20), 🧠 steps take 1-30 characters; you can resubmit before time runs out |
| `/game emoji cancel` | Host | Cancel the game (no stats recorded) |
| `/game emoji help` | Anyone | Show the command help |

Emoji Telephone doesn't support bots; `addbot` is rejected.

## Buttons

- Room message: "Join", "Leave", "Start"
- Step message: "✍️ Answer" (shows only you what you got and opens the answer window; if the window won't open, use `/game emoji send <answer>`)
- Voting message: "🎨 Vote best emoji", "🧠 Vote best guess" (opens a menu of entry numbers only you can see; pressing one casts your vote, and you can change it before time runs out)
- Game over: "Play again" (only players from the last game can press it; whoever presses it becomes the new host)
