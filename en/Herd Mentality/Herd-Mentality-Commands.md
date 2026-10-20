# Herd Mentality: Commands

Type every command in the channel where you want to play. Invite the bot to the channel first: `/invite @gamebuddy`.

## Slash commands

| Command | Who | When | What it does |
|---|---|---|---|
| `/game herd new` | Anyone | No game in the channel | Open a room |
| `/game herd start` | Host | In the room, 4-12 players | Start the game |
| `/game herd answer <answer>` | Players in this game | While answering | Answer (1-20 characters, can be changed until answers are grouped), same as pressing "✍️ Answer" |
| `/game herd merge <number> <number>…` | Host | While merging | Merge groups that mean the same thing, e.g. `merge 1 3` |
| `/game herd done` | Host | While merging | Finish merging and score the question |
| `/game herd cancel` | Host | Any time | Cancel the game |
| `/game herd help` | Anyone | Any time | Show the command help |

## Buttons

| Button | Where | Who can press |
|---|---|---|
| Join / Leave, Start | The room post in the channel | Anyone / host |
| ✍️ Answer | The question message in the channel (opens a window only you can see) | Players in this game |
| Groups, 🔗 Merge, ✅ Done | The merge menu only the host can see | Host |
| Play again | The channel (after the game ends) | Any player from the last game |

For the full rules, see [[Herd Mentality Rules|Herd-Mentality-Rules]].
