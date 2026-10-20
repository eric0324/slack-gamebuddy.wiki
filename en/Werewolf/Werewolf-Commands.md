# Werewolf: Commands

Type every command in the channel where you want to play. Every `/werewolf` below can also be written as `/game werewolf` (e.g. `/game werewolf new`). Invite the bot to the channel first: `/invite @werewolf`.

## Slash commands

| Command | Who | When | What it does |
|---|---|---|---|
| `/werewolf new` | Anyone | No game in the channel | Opens a room; whoever opens it is the host and joins automatically |
| `/werewolf addbot [count]` | Host | In the room | Adds bot players; 1 if no count, up to 12 players |
| `/werewolf removebot [count]` | Host | In the room | Removes bots, most recently added first; 1 if no count |
| `/werewolf start` | Host | In the room, 6-12 players | Starts the game, deals roles and begins the first night |
| `/werewolf next` | Host | Discussion, last words, tiebreak speeches | Skips the current speaker (e.g. someone is away) |
| `/werewolf vote` | Host | Discussion | Ends the discussion and goes straight to the exile vote |
| `/werewolf cancel` | Host | Any time | Cancels the game |
| `/werewolf stats` | Anyone | Any time | Shows your record in this channel (only you see it) |
| `/werewolf stats @someone` | Anyone | Any time | Shows a player's record in this channel (only you see it) |

Stats only count games with all human players that reached a result (games with bots and cancelled games don't count). They include totals, Village/Werewolves team and per-role games, wins and win rate, tracked separately per channel.

Typing `/werewolf` with an unknown subcommand shows the help (only you see it). Pressing a game button when you're not in the game shows "You're not in this game."

## Buttons

Apart from commands, everything in the game is done with buttons:

| Button | Where | Who can press |
|---|---|---|
| Join / Leave | Room announcement in the channel | Anyone (before the game starts) |
| Start | Room announcement in the channel | Host (same as `/werewolf start`, needs 6-12 players) |
| Kill target / No kill | Werewolf group DM | Living Werewolves and Wolf King |
| Check target | Seer's DM | Living Seer |
| Use antidote / Poison / Skip | Witch's DM | Living Witch |
| Shoot target / Don't shoot | Wolf King's DM | A Wolf King who just died and can shoot |
| Duel target | Knight's DM | A Knight who hasn't dueled yet (only during the discussion) |
| Done speaking | Channel | The current speaker (including last words) |
| Vote target / Abstain | Channel | Living players (tied players can't vote in a tiebreak) |
| Play again | Channel (after a game ends) | Any human player from the last game; whoever presses it becomes the new host |

See [[Werewolf Rules|Werewolf-Rules]] for the full rules.
