# Werewolf: Rules

These are the current rules of the Slack Werewolf bot. The bot is the moderator: it deals roles, collects night actions, keeps time, counts votes and decides the winner, so everyone gets to play.

## Rooms and players

See [[Werewolf Commands|Werewolf-Commands]] for every command and button.

- The game needs **6-12 players**, bots included
- Only one game per channel at a time
- If the host leaves before the game starts, the room is cancelled

## Role setup

| Players | Werewolf | Wolf King | Seer | Witch | Knight | Villager |
|---|---|---|---|---|---|---|
| 6 | 2 | – | 1 | 1 | – | 2 |
| 7 | 2 | – | 1 | 1 | – | 3 |
| 8 | 3 | – | 1 | 1 | – | 3 |
| 9 | 3 | – | 1 | 1 | 1 | 3 |
| 10 | 2 | 1 | 1 | 1 | 1 | 4 |
| 11 | 3 | 1 | 1 | 1 | 1 | 4 |
| 12 | 3 | 1 | 1 | 1 | 1 | 5 |

The Werewolves and the Wolf King are the **werewolf team**; the Seer, Witch and Knight are the **special roles**. When the game starts, the bot tells you your role by **DM**. The werewolf team is put into one group DM, so they know their teammates and who the Wolf King is.

## Roles

### 🐺 Werewolf
- Each night, choose a player to kill in the werewolf DM, or choose "**No kill**"
- Every choice is a vote; the option with the most votes wins, and ties are broken at random
- Every werewolf sees the others' choices; with 30 seconds left, those who haven't chosen get a reminder
- As soon as all werewolves have chosen, the target is decided; if time runs out with no choices, nobody is killed that night

### 👑 Wolf King
- On the werewolf team: kills with the other werewolves each night, shows up as "werewolf" to the Seer, and counts as a werewolf for winning
- **When he dies, he may shoot** one player to take with him, or choose not to shoot
- He can shoot after any death except **being poisoned by the Witch**: exiled, killed by werewolves, or dueled by the Knight
- If he has last words, he speaks first and then shoots; if the game is already decided when he dies, he doesn't get to shoot

### 🔮 Seer
- Each night, check one player (not yourself)
- You only learn whether they are "**good**" or a "**werewolf**", not their exact role

### 🧪 Witch
- You have one **antidote** and one **poison** for the whole game, each usable once
- **At most one potion per night**
- While you still have the antidote, you see who was killed tonight; once it's used, you no longer see this
- You can **save yourself only on the first night**
- The poison works on any living player (not yourself)

### 🗡️ Knight
- Once per game you may **duel**, only during the day discussion
- When the day starts, you get a DM with duel buttons
- The duel is revealed in the channel: "Knight X reveals and challenges Y to a duel!"
- **If the target is a werewolf** (including the Wolf King): they are out with no last words, the day ends and night falls immediately (the Wolf King shoots first)
- **If the target is good**: the Knight is out with no last words, and the day continues

### 🧑‍🌾 Villager
- No special powers; find the werewolves through reasoning and the day vote

## Game flow

### 🌙 Night
1. The werewolves choose a target while the Seer checks someone
2. Once the werewolves decide, the Witch acts
3. Each role has **60 seconds**; running out of time counts as passing
4. When everyone is done, morning comes

### ☀️ Day
1. **Deaths**: only who died is announced, not how or their role; if nobody died, it was a peaceful night
2. **Last words**: players killed on the first night each get **30 seconds** of last words, in the announced order (deaths from the second night on get none)
3. **Shooting**: if the Wolf King was killed by werewolves, he shoots after his last words
4. **Discussion**: (the Knight may duel during this time) a random player starts, then players speak in joining order, **40 seconds** each; press "Done speaking" when you finish
5. **Exile vote**: after everyone has spoken, vote with the channel buttons. You have **60 seconds** and can change your vote; not voting counts as abstaining
6. **Exile**: the player with the most votes is exiled and gets **30 seconds** of last words; an exiled Wolf King shoots after his last words
7. Next night

### ⚔️ Tiebreak
- If the first vote ends in a tie, the tied players each speak again for **40 seconds**, in joining order
- Then there's a new vote, only for the tied players or Abstain, and **the tied players can't vote**
- If the tiebreak vote is still tied (or everyone abstains), nobody is exiled that day

### Other rules
- Dead players can't vote or use abilities, and should stay silent in the channel (Slack can't mute them, so please play fair)
- Players shot by the Wolf King or dueled out by the Knight get no last words
- You can vote for yourself

## Winning

- **The village wins**: all werewolves (including the Wolf King) are dead
- **The werewolves win**: all villagers are dead, **or** all special roles are dead, **or** the living werewolves (including the Wolf King) are equal to or more than the living good players
- If both are true at once, the village wins
- The game checks after every death; once a side wins, the game ends and everyone's role is revealed
- After the game, a "Play again" button appears. Any player from the last game can press it to open a new empty room (whoever presses it becomes host; everyone else presses "Join" again)

## 🤖 Bot players

- Each bot gets a simple English name such as 🤖Sam, 🤖Stephen or 🤖Carmen, never repeated in the same game
- Bots act immediately and randomly when it's their turn
- Bot werewolves only kill non-werewolves and never choose "No kill"
- When it's a bot's turn to speak, it says a random line suspecting someone, and votes for that player that day (or at random if they aren't a candidate)
- Bots never vote for themselves or abstain
- Bots also give last words, and defend themselves in a tiebreak
- Bots speak according to their role:
  - A Seer bot reveals its real checks every day ("I'm the Seer. Night 1: X is a werewolf."), and also in its last words if it dies on the first night
  - Werewolf bots pretend to be good and never suspect or vote for a teammate; on day one there's a 50% chance one claims to be the Seer and reports a fake werewolf
  - Witch and Knight bots don't reveal themselves normally, only when suspected or in a tiebreak
  - Good bots follow reported werewolf checks when suspecting and voting (from bots, or from humans using the phrases below)

### Helping bots understand you

Bots read what living players type in the channel during the day and match fixed phrases (dead players giving last words count too). Mention players with @mention or type a bot's name (e.g. Sam); mentioning one player per sentence works best:

| What you type | What the bot understands |
|---|---|
| "I'm the seer", "I am the seer" | You claim to be the Seer |
| (after claiming Seer) "@X is a wolf", "@X is a werewolf" | You report X as a werewolf; good bots will vote X |
| (after claiming Seer) "@X is good", "@X is innocent" | You report X as good |
| "@X is suspicious", "I suspect @X", "vote @X" | You suspect X; a suspected special-role bot will reveal itself |
| "I'm the witch", "I'm the knight" | You claim a special role; good bots will be less suspicious of you |

Bots just quietly take note and use it when they speak and vote; they don't reply in the channel.
- Bot Knights never duel; a bot Wolf King shoots or passes at random when it dies
