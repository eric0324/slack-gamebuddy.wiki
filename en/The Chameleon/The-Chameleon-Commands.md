# The Chameleon: Commands

Type every command in the channel where you want to play. Invite the bot to the channel first: `/invite @gamebuddy`.

## Slash commands

| Command | Who | When | Description |
|---|---|---|---|
| `/game chameleon new` | Anyone | No game in the channel | Open a room |
| `/game chameleon start` | Host | In the room, 3-8 players | Start the game |
| `/game chameleon say <word>` | Player whose turn it is | While saying words | Say a word (backup for the "✍️ Say a word" pop-up) |
| `/game chameleon next` | Host | While saying words | Skip the current speaker |
| `/game chameleon vote` | Host | During discussion | Start the vote early |
| `/game chameleon guess <word or coordinate>` | The caught chameleon | While guessing | Guess the secret word, e.g. `guess grape` or `guess B2` |
| `/game chameleon cancel` | Host | Any time | Cancel the game (reveals the secret word and the chameleon) |
| `/game chameleon help` | Anyone | Any time | Show the command help |

## Buttons

| Button | Where | Who can press |
|---|---|---|
| Join / Leave, Start | Room post in the channel | Anyone / host |
| ✍️ Say a word | Channel (when it's someone's turn) | The player whose turn it is (opens an input pop-up) |
| 🗳️ Start vote | Channel (during discussion) | Host |
| Player names (vote) | Channel (during the vote) | All players (only you see your result) |
| A1 Apple through D4 Grapefruit (16 words) | Channel (after the chameleon is caught) | The chameleon |
| Play again | Channel (after the game ends) | Any player from the last game |

For the full rules, see [[The Chameleon rules|The-Chameleon-Rules]].
