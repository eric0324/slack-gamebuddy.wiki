# 🚀 The Crew: Commands

## Slash commands

| Command | Who | Description |
|---|---|---|
| `/game crew new` | Anyone | Open a room; defaults to the highest mission unlocked in this channel (mission 40 once everything is cleared) |
| `/game crew start` | Host | Start the game, needs 3-5 players |
| `/game crew level` | Anyone | Show only you the missions unlocked in this channel (number, name, task count, special rules) |
| `/game crew level <n>` | Host (before start) | Switch to mission n; unlocked missions only |
| `/game crew reset` | Host (before start) | Reset this channel's progress. A "⚠️ Confirm reset" button appears first; pressing it resets progress so only mission 1 is unlocked |
| `/game crew cancel` | Host | Cancel the game (no stats, progress unchanged) |
| `/game crew help` | Anyone | Command help |

`/game crew addbot`: The Crew doesn't support bots.

## Buttons

| Button | Where | Description |
|---|---|---|
| Join / Leave / Start | Room message | Same as other games; if the host leaves before the start, the room is cancelled |
| 🃏 Hand | Assignment and table messages | Only you see your hand and tasks; on your turn it lists the cards you can play |
| Task buttons | Task-picking message | Pick a task on your turn (60 seconds; on timeout the first one is picked for you) |
| 🙋 Want it / 🙅 Pass | 🎖️ Commander's decision | Say whether you want this task (shown publicly) |
| 🙋 I can / 🙅 I can't | 🎯 Solo task | Answer whether you can handle every task (shown publicly) |
| Player buttons | Assignment / solo task / crew member down | Only the commander can press these |
| 📡 Communicate | Table message | Once per player per mission, before the first card of a trick; missions with 📴 Radio silence don't have this button |
| 🔁 Transfer task | Table message | With 5 players, from mission 15 on, in missions without 🎯/🎖️: transfer once before the first card of the first trick |
| 🚀 Next mission / 🔁 Retry mission | At the end | This is "Play again": only players from the last game can press it, and whoever presses it becomes the new host |

## Timers

| Step | Time | On timeout |
|---|---|---|
| Picking tasks | 60 seconds each | The first remaining task is picked automatically |
| Commander's decision | 90 seconds per task | Goes to the player with the fewest tasks |
| Choosing the solo player | 90 seconds | The first player who answered "I can", otherwise the player after the commander |
| Choosing who is down | 90 seconds | The player after the commander |
| Start of each trick | 10 seconds | Communication time, no playing |
| Playing a card | 2 minutes per card | The system plays your lowest legal card |
