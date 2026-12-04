# Color Duel: Commands

Type every command in the channel where you want to play. Invite the bot to the channel first: `/invite @gamebuddy`.

## Slash commands

| Command | Who | When | What it does |
|---|---|---|---|
| `/game colorduel new` | Anyone | No game in the channel | Open a room |
| `/game colorduel start` | Host | In the room, exactly 2 players | Start the game |
| `/game colorduel set 0 1 4 6 7` | Players in this game | Choosing cards, before you've set yours | Submit your hand privately, same as the form |
| `/game colorduel hand` | Players in this game | After the game starts | Reopens the setup button if you haven't set your hand, or your card buttons when it's your turn; otherwise privately shows your remaining cards |
| `/game colorduel cancel` | Before the start: host; after: players in this game | Any time | Cancel the game |
| `/game colorduel help` | Anyone | Any time | Show the command help |

## Buttons

| Button | Where | Who can press |
|---|---|---|
| Join / Leave, Start | The room post in the channel | Anyone / host |
| Set your five cards | A message only you can see | Players in this game |
| Your cards (e.g. "🔵 7") | A message only you can see | The player whose turn it is |
| Play again | The channel (after the game ends) | Players from this game |

For the full rules, see [[Color Duel Rules|Color-Duel-Rules]].
