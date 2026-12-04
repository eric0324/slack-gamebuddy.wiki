# Just One: Commands

Type every command in the channel where you want to play; nobody else sees the slash command itself. Invite the bot to the channel first: `/invite @gamebuddy`.

## Slash commands

| Command | Who | When | Description |
|---|---|---|---|
| `/game justone new` | Anyone | No game in the channel | Open a room |
| `/game justone start` | Host | In the room, 3-7 players | Start the game |
| `/game justone clue <word>` | Everyone except the guesser | While giving clues | Give one clue; you can send a new one to replace it. Same as pressing "✏️ Give a clue" |
| `/game justone guess <word>` | The guesser | While guessing | Make one guess. Same as pressing "💬 Guess" |
| `/game justone next` | Host | During the game | Skip a stuck step (ends clue-giving early, or counts as a skip while guessing) |
| `/game justone cancel` | Host | Any time | Cancel the game |
| `/game justone help` | Anyone | Any time | Show the command help |

## Buttons

| Button | Where | Who can press |
|---|---|---|
| Join / Leave | Room post in the channel | Anyone (before the game starts) |
| Start | Room post in the channel | Host |
| ✏️ Give a clue | Channel, under the round announcement | Everyone except the guesser |
| 💬 Guess, Skip | Channel | The guesser |
| Play again | Channel (after the game ends) | Any player from the last game |

For the full rules, see [[Just One rules|Just-One-Rules]].
