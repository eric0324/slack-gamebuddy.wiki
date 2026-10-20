# Undercover: Commands

Type every command in the channel where you want to play. Invite the bot to the channel first: `/invite @gamebuddy`.

## Slash commands

| Command | Who | When | Description |
|---|---|---|---|
| `/game undercover new` | Anyone | No game in the channel | Open a room; whoever opens it is the host and joins automatically |
| `/game undercover addbot [count]` | Host | In the room | Add bots to fill seats (1 if no count is given), up to 12 players |
| `/game undercover removebot [count]` | Host | In the room | Remove bots, starting with the last one added |
| `/game undercover start` | Host | In the room, 4-12 players | Start the game: send out words and begin the first round of descriptions |
| `/game undercover next` | Host | Descriptions, tiebreaker descriptions | Skip the current speaker (e.g. someone is away) |
| `/game undercover vote` | Host | Descriptions | End descriptions and go straight to the vote |
| `/game undercover cancel` | Host | Any time | Cancel the game |
| `/game undercover guess <word>` | Mr. White after being voted out | Within 60 seconds of being voted out | Guess the civilian word; a correct guess wins for the undercover side |
| `/game undercover help` | Anyone | Any time | Show the command help (only you can see it) |

Type `/game` to see every game you can play.

## Buttons

| Button | Where | Who can press |
|---|---|---|
| Join / Leave | Room post in the channel | Anyone (before the game starts) |
| Start | Room post in the channel | Host (needs 4-12 players) |
| End turn | Channel | The current speaker |
| Player to vote for / Abstain | Channel | Living players (tied players can't vote in a tiebreaker) |
| Play again | Channel (after the game ends) | Any human player from the last game; whoever presses it becomes the new host |

For the full rules, see [[Undercover rules|Undercover-Rules]].
