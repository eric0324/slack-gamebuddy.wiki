# 6 nimmt!: Commands

Type all commands in the channel where you want to play. Invite the bot to the channel first: `/invite @gamebuddy`.

## Slash commands

| Command | Who | When | What it does |
|---|---|---|---|
| `/game nimmt new` | Anyone | No game in the channel | Open a room |
| `/game nimmt addbot [count]` | Host | In the room | Add bots to fill seats (1 if no count is given) |
| `/game nimmt removebot [count]` | Host | In the room | Remove bots (most recently added first) |
| `/game nimmt start` | Host | In the room, 2-10 players | Start the game |
| `/game nimmt play 37` | Players in this game | While picking | Pick a card from your hand (a backup to the buttons) |
| `/game nimmt cancel` | Host | Any time | Cancel the game |
| `/game nimmt help` | Anyone | Any time | Show the command help |

## Buttons

| Button | Where | Who can press |
|---|---|---|
| Join / Leave, Start | Room announcement in the channel | Anyone / host |
| 🃏 Pick a card | Channel (the hand menu is only visible to you) | Players in this game |
| Row 1-4 | Channel (when a card is lower than every row) | The player who played that card |
| Play again | Channel (after the game ends) | Any player from the last game |

See [[6 nimmt! Rules|6-nimmt!-Rules]] for the full rules.
