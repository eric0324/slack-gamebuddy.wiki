# Wavelength co-op: Rules

For every command and button, see [[Wavelength co-op Commands|Wavelength-co-op-Commands]].

## Room and clue order

- The game needs **2-12 human players** and **doesn't support bots**
- Everyone is on **one team**; the clue order is random and starts over after everyone has had a turn
- A game has **7 clues** by default; each bullseye adds one more (no limit)
- With more than 7 players and no extra clues, the players at the end of the order won't give a clue this game (the order is reshuffled when you play again)

## Each clue

Each phase lasts at most **3 minutes**; as soon as everyone who needs to guess has guessed, the next phase starts.

### 1. Giving the clue
- The bot DMs the psychic this round's **spectrum** (for example "Cold ↔ Hot") and the **target** (0-10, 0 is the far left, 10 is the far right)
- The psychic goes back to the channel, presses "✍️ Write a clue" and types one clue (1-30 characters) in the pop-up
- For example, with the spectrum "Cold ↔ Hot" and target 8, you could say "hot pot"
- No clue within 3 minutes: the round is skipped and scores 0, and **it still uses up a clue**

### 2. Everyone guesses the spot
- **Everyone except the psychic** presses 0-10 and can change their pick; the channel doesn't show who picked what
- The team answer is the **average of all picks, rounded** (for example 6 and 9 → 8)
- When the 3 minutes are up, only the picks made so far count; nobody picks: the round scores 0

## Scoring

| Distance between team answer and target | Points |
|---|---|
| 0 (bullseye) | 4, **plus an extra clue** |
| 1 | 3 |
| 2 | 2 |
| 3 or more | 0 |

After each round, the target, the team answer, the points for this clue and the total are announced.

## End and rating

When the clues run out, the total score and a rating are announced:

| Total | Rating |
|---|---|
| 0-3 | 📻 Bad signal. Do you even know each other? |
| 4-6 | 🤔 A bit in sync, still needs practice |
| 7-9 | 🙂 Not bad, you must be good friends |
| 10-12 | 😎 Great teamwork! |
| 13-15 | 🔥 Totally in sync |
| 16-18 | 🧠 Do you all share one brain? |
| 19-21 | 🛸 Masters of telepathy |
| 22+ | 🌌 Cosmic-level brainwave sync |
