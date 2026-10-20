# Taboo: Commands

Type every command in the channel where you want to play. Invite the bot to the channel first: `/invite @gamebuddy` (the bot has to be in the channel to read everyone's descriptions and guesses).

## Slash commands

| Command | Who | When | Description |
|---|---|---|---|
| `/game taboo new` | Anyone | No game in the channel | Open a room |
| `/game taboo start` | Host | In the room, 4-12 players | Start the game |
| `/game taboo skip` | Describer | While describing | Skip the current card, the other team gets +1 (backup for the button) |
| `/game taboo card` | Describer | While describing | See the current card again (if the card message disappeared) |
| `/game taboo cancel` | Host | Any time | Cancel the game (no stats recorded) |
| `/game taboo help` | Anyone | Any time | Show the command help |

## Channel messages

| Action | Who | When | Description |
|---|---|---|---|
| Type a description in the channel | Describer | While describing | Containing the word or a taboo word is a foul |
| Type a guess in the channel | The describer's teammates | While describing | Containing the word is a correct guess |
| Type in the channel | Other team, spectators | Any time | Ignored |

## Buttons

| Button | Where | Who can press |
|---|---|---|
| Join / Leave, Start | Room post in the channel | Anyone / host |
| ▶️ Start | Channel (each round's ready step) | This round's describer |
| ⏭️ Skip | The card (only the describer sees it) | Describer |
| Play again | Channel (after the game ends) | Any player from the last game |

For the full rules, see [[Taboo rules|Taboo-Rules]].
