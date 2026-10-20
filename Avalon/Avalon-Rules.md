# Avalon: Rules

## Rooms and player count

For every command and button, see [[Avalon Commands|Avalon-Commands]].

- The game needs **5-10 players**, bots included
- Only one game can run in a channel at a time (of any kind)

## Roles

| Players | Good | Evil |
|---|---|---|
| 5 | Merlin, Percival, Loyal Servant ×1 | Assassin, Morgana |
| 6 | Merlin, Percival, Loyal Servant ×2 | Assassin, Morgana |
| 7 | Merlin, Percival, Loyal Servant ×2 | Assassin, Morgana, Minion ×1 |
| 8 | Merlin, Percival, Loyal Servant ×3 | Assassin, Morgana, Minion ×1 |
| 9 | Merlin, Percival, Loyal Servant ×4 | Assassin, Morgana, Minion ×1 |
| 10 | Merlin, Percival, Loyal Servant ×4 | Assassin, Morgana, Minion ×2 |

(Loyal Servant = Loyal Servant of Arthur; Minion = Minion of Mordred.)

When the game starts, the bot tells each player their role by **DM**:

| Role | Team | What they know |
|---|---|---|
| 🧙 Merlin | Good | Who all the evil players are (but not which role each has). Guide the good team without being spotted |
| 🛡️ Percival | Good | Which two players are Merlin and Morgana, but not which is which |
| ⚔️ Loyal Servant of Arthur | Good | Nothing extra |
| 🗡️ Assassin | Evil | Who the other evil players are; can assassinate Merlin if good completes 3 quests |
| 🔮 Morgana | Evil | Who the other evil players are; looks the same as Merlin to Percival |
| 😈 Minion of Mordred | Evil | Who the other evil players are |

Human evil players are pulled into an **evil team's private group** where they can plan in secret.

## Team sizes

There are 5 quests. Team size for each quest:

| Players | Quest 1 | Quest 2 | Quest 3 | Quest 4 | Quest 5 |
|---|---|---|---|---|---|
| 5 | 2 | 3 | 2 | 3 | 3 |
| 6 | 2 | 3 | 4 | 3 | 4 |
| 7 | 2 | 3 | 3 | 4* | 4 |
| 8-10 | 3 | 4 | 4 | 5* | 5 |

\* With 7 or more players, the 4th quest needs **2 fail cards** to fail.

## Each round

1. **Announcement**: quest number, team size, leader, quest progress and how many teams have been rejected in a row. The first leader is random; leadership passes to the next player after every team proposal
2. **Speeches**: starting with the player after the leader, **the leader speaks last**. Each player has **40 seconds** and can press "End speech" when done
3. **Leader picks the team**: the leader has **90 seconds**. Press a player button to add them and press again to remove; "Confirm team" only works when the team is the right size. On timeout, the system fills the team at random
4. **Team vote**: everyone presses "👍 Approve" or "👎 Reject" within **60 seconds**. You can change your vote, and no vote counts as approve. Every vote is revealed afterwards
   - **More than half** approve (a tie is not enough): the team goes on the quest and the rejection count resets
   - Otherwise the team is rejected; leadership passes to the next player for new speeches and a new team
5. **Quest**: the bot DMs each team member. Good players only get "✅ Success"; evil players can choose "✅ Success" or "❌ Fail". **60 seconds**; no choice counts as success
   - Only the number of fail cards is revealed, **not who played them**

## Winning

- **Evil wins**: 3 quests fail, or **5 teams in a row** are rejected for the same quest
- **3 quests succeed**: the assassination begins
  - The channel reveals every evil player, and evil discusses in their private group who Merlin is
  - The Assassin picks one good player to strike within **60 seconds** (random on timeout)
  - Hit Merlin and **evil steals the win**; miss and **good wins**
- When the game ends, everyone's role and the results of all 5 quests are revealed, and a "Play again" button appears

## 🤖 Bot players

- Bots show up with names like 🤖Sam or 🤖Carmen
- When speaking, they say a random generic line
- As leader they pick players at random; an evil bot always puts itself on the team
- They approve if they're on the team, otherwise vote at random
- On quests, good bots play Success and evil bots always play Fail
- An Assassin bot strikes a random good player
