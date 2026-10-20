# Codenames: Commands

Type every command in the channel where you want to play. Invite the bot to the channel first: `/invite @gamebuddy`.

## Slash commands

| Command | Who | When | Description |
|---|---|---|---|
| `/game codenames new` | Anyone | No game in the channel | Open a room; whoever opens it is the host and joins automatically |
| `/game codenames start` | Host | In the room, 4-12 players | Start the game: split teams, set up the board, and DM the key to the spymasters |
| `/game codenames clue <word> <number>` | Current team's spymaster | When it's your team's turn to give a clue | Give a clue; the number is 1-9 and the word can't be an unrevealed word on the board |
| `/game codenames next` | Host | During the game | End the current team's turn right away (e.g. the spymaster is away) |
| `/game codenames cancel` | Host | Any time | Cancel the game |
| `/game codenames help` | Anyone | Any time | Show the command help (only you can see it) |

Type `/game` to see every game you can play.

## Buttons

| Button | Where | Who can press |
|---|---|---|
| Join / Leave | Room post in the channel | Anyone (before the game starts) |
| Start | Room post in the channel | Host (needs 4-12 players) |
| Word cards | The board in the channel | Operatives on the guessing team (not the spymaster) |
| End guessing | Channel | Operatives on the guessing team (after at least one guess) |
| Play again | Channel (after the game ends) | Any player from the last game; whoever presses it becomes the new host |

For the full rules, see [[Codenames rules|Codenames-Rules]].
