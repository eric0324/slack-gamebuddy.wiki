# Spyfall: Commands

Type every command in the channel where you want to play. Invite the bot to the channel first: `/invite @gamebuddy`.

## Slash commands

| Command | Who | When | Description |
|---|---|---|---|
| `/game spyfall new` | Anyone | No game in the channel | Open a room; whoever opens it is the host and joins automatically |
| `/game spyfall addbot [count]` | Host | In the room | Add bots to fill seats (1 if no count is given), up to 10 players |
| `/game spyfall removebot [count]` | Host | In the room | Remove bots, starting with the last one added |
| `/game spyfall start` | Host | In the room, 4-10 players | Start the game: DM the location and begin the questions |
| `/game spyfall next` | Host | During questions | Skip a stuck step (picks someone at random if the asker hasn't chosen, or moves on if the person asked hasn't answered) |
| `/game spyfall vote` | Host | During questions | End questioning and go straight to the vote |
| `/game spyfall cancel` | Host | Any time | Cancel the game |
| `/game spyfall guess <location>` | The spy | During questions (either spy, once), or the accused spy within 60 seconds | Guess the location; correct means the spy wins, wrong means the civilians win |
| `/game spyfall help` | Anyone | Any time | Show the command help (only you can see it) |

Type `/game` to see every game you can play.

## Buttons

| Button | Where | Who can press |
|---|---|---|
| Join / Leave | Room post in the channel | Anyone (before the game starts) |
| Start | Room post in the channel | Host (needs 4-10 players) |
| Pick who to ask | Channel | The current asker |
| Done answering | Channel | The person being asked |
| End turn | Channel (tiebreaker defense) | The player currently defending |
| Player to vote for / Abstain | Channel | All players (tied players can't vote in a tiebreaker) |
| Play again | Channel (after the game ends) | Any human player from the last game; whoever presses it becomes the new host |

For the full rules, see [[Spyfall rules|Spyfall-Rules]].
