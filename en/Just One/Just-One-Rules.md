# Just One: Rules

For every command and button, see [[Just One commands|Just-One-Commands]].

## Rooms and players

- The game needs **3-7 human players** and **doesn't support bots**
- A channel can only run one game at a time (of any kind)

## The deck

- **13 words** are drawn at random from the word list to form the deck
- A random player guesses first, then players take turns in join order

## Each round

1. **Answer by DM**: everyone except the guesser gets this round's word
2. **Give clues** (90 seconds): press "✏️ Give a clue" under the round announcement and type one clue in the window (or use `/game justone clue <word>`)
   - It must be a single word (no spaces); you can send a new one before time runs out to replace it
   - Nobody else sees what you type in the window or a slash command; the channel only shows how many clues are in
3. **Remove duplicates**: clues that are the same after trimming spaces and ignoring case are **all removed**, and so is any clue that matches the answer
4. **Guess** (90 seconds): the remaining clues are posted in the channel, and the guesser presses "💬 Guess" and types one guess in the window (or uses `/game justone guess <word>`), or presses "Skip"
   - Matching ignores leading/trailing spaces and case
   - Running out of time counts as a skip

## Scoring

| Result | Effect |
|---|---|
| Correct | This card scores |
| Skip | This card is discarded |
| Wrong | This card is discarded, **plus one more from the deck** (if the deck is empty, a scored card is discarded instead) |

## Game end and rating

The game ends when the deck runs out, and you get the official rating for your score:

| Score | Rating |
|---|---|
| 13 | Perfect score |
| 12 | Incredible |
| 11 | Awesome |
| 9-10 | Great job |
| 7-8 | Not bad |
| 4-6 | Okay |
| 0-3 | Try again |
