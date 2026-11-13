# Math Duel: Commands

Type every command in the channel where you want to play. Invite the bot to the channel first: `/invite @gamebuddy`.

## Slash commands

| Command | Who | When | What it does |
|---|---|---|---|
| `/game math new` | Anyone | No game in the channel | Open a room |
| `/game math start` | Host | In the room, 2-8 players | Start the game and show the settings panel |
| `/game math set <setting>…` | Host | Settings panel | Change several settings at once, e.g. `set fractions hell 20`; options: fractions, arithmetic, easy, normal, hard, hell, 10, 15, 20 (not case-sensitive) |
| `/game math go` | Host | Settings panel | Start the questions with the current settings, same as pressing "▶️ Start" |
| `/game math answer <option>` | Players in this game | While answering | Answer, e.g. `answer 42` or `answer <`, same as pressing an option button; one answer per question |
| `/game math cancel` | Host | Any time | Cancel the game |
| `/game math help` | Anyone | Any time | Show the command help |

## Buttons

| Button | Where | Who can press |
|---|---|---|
| Join / Leave, Start | The room post in the channel | Anyone / host |
| Mode, difficulty, number of questions, ▶️ Start | The settings panel in the channel | Host |
| Answer options | The question message in the channel | Players in this game |
| Play again | The channel (after the game ends) | Any player from the last game |

For the full rules, see [[Math Duel Rules|Math-Duel-Rules]].
