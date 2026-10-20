# Sushi Go!: Commands

Enter all commands in the channel where you want to play. Invite the bot to the channel first: `/invite @gamebuddy`.

## Slash commands

| Command | Who | When | Description |
|---|---|---|---|
| `/game sushigo new` | Anyone | No game in the channel | Open a room |
| `/game sushigo addbot [count]` | Host | In the room | Add bots to fill seats (default 1) |
| `/game sushigo removebot [count]` | Host | In the room | Remove bots (most recently added first) |
| `/game sushigo start` | Host | In the room, 2-5 players | Start the game |
| `/game sushigo cancel` | Host | Any time | Cancel the game |
| `/game sushigo help` | Anyone | Any time | Show the command help |

## Buttons

| Button | Where | Who |
|---|---|---|
| Join / Leave, Start | Room announcement in the channel | Anyone / host |
| 🍣 My hand | Table message in the channel (the hand menu is only visible to you) | Players in this game |
| 🥢 Use chopsticks to play another card? (card buttons) / Don't use chopsticks | Only visible to you (with chopsticks on your table, after picking your first card) | Players in this game |
| Play again | Channel (after the game ends) | Any player from the last game |

For the full rules, see [[Sushi Go! Rules|Sushi-Go!-Rules]].
