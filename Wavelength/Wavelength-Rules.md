# Wavelength: Rules

For every command and button, see [[Wavelength Commands|Wavelength-Commands]].

## Room and teams

- The game needs **4-12 human players** and **doesn't support bots**
- At the start, players are randomly split into **🟠 Orange** and **🟣 Purple** (team sizes differ by at most 1)
- The teams take turns giving clues, **everyone gives one clue**, and the game ends when everyone has had a turn

## Each clue

Each phase lasts at most **3 minutes**; as soon as everyone who needs to vote has voted, the next phase starts.

### 1. Giving the clue
- The bot DMs the psychic this round's **spectrum** (for example "Cold ↔ Hot") and the **target** (0-10, 0 is the far left, 10 is the far right)
- The psychic goes back to the channel, presses "✍️ Write a clue" and types one clue (1-30 characters) in the pop-up
- For example, with the spectrum "Cold ↔ Hot" and target 8, you could say "hot pot"
- No clue within 3 minutes: the round is skipped and neither team scores

### 2. Teammates guess the spot
- The psychic's **teammates** each press 0-10 and can change their pick; the channel doesn't show who picked what
- The team answer is the **average of all picks, rounded** (for example 6 and 9 → 8)
- Nobody picks: the round scores 0

### 3. The other team guesses left or right
- The **other team** guesses whether the target is "⬅️ Left" or "Right ➡️" of the team answer, and can change their pick
- Majority vote; a tie or no votes counts as no guess

## Scoring

| Distance between team answer and target | Psychic's team scores |
|---|---|
| 0 (bullseye) | 4 |
| 1 | 3 |
| 2 | 2 |
| 3 or more | 0 |

- The other team scores **1 point** for guessing the right direction; if the team answer hits the target exactly, the other team scores nothing
- After each round, the target, the answer and both teams' scores are announced
- When everyone has given a clue, **the team with more points wins**; equal scores are a tie
