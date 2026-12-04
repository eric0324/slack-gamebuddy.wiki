# Color Duel: Rules

## Setup

- Exactly 2 human players, no bots
- When the host presses "Start", the channel posts a start announcement. **Lead colors, reveals and scores are all posted in that announcement's thread**
- The first leader is chosen at random

## Choosing your cards

After the game starts, each player privately sees a "Set your five cards" button that opens a form. You can also type `/game colorduel set 0 1 4 6 7`.

- Enter **five integers from 0 to 7**, separated by spaces or commas
- Use each number **at most twice**
- The five numbers **add up to 18 or less**
- GameBuddy sorts them low to high into 🔵 🟣 🟡 🟣 🔵

For example, `7 0 4 1 6` becomes:

| 🔵 | 🟣 | 🟡 | 🟣 | 🔵 |
|---|---|---|---|---|
| 0 | 1 | 4 | 6 | 7 |

So **the same color can be your lowest card or your highest**: 🔵 is the lowest or highest, 🟣 is the second lowest or second highest, and only 🟡 is always the middle card.

- If your hand is invalid (wrong count, out of range, a number used three times, or a total over 18), only you see the error and you can try again
- A valid hand is locked and can't be changed; the channel only announces that you're ready, never the numbers
- Round 1 starts once both players are ready

## Each round

### 1. The leader plays

The leader privately sees their remaining cards and picks one; it's locked as soon as it's picked. The channel shows **the card's color**, not its number.

### 2. The other player replies

The other player privately sees something like "Your opponent shows 🔵" and picks one of their remaining cards, which is locked right away.

### 3. Reveal

The channel shows both cards' colors and numbers:

- The higher number scores **1 point**
- If the numbers are equal, neither player scores
- The current score is shown

Played cards are used up. The other player leads the next round.

## End of the game

- After 5 rounds (each player has played all five cards), **the higher score wins**; equal scores are a draw
- A "Play again" button appears afterwards; only players from this game can press it, and whoever presses it hosts the new room

## Cancelling

- Before the game starts, only the host can cancel with `/game colorduel cancel`
- After it starts (choosing or playing cards), **either player** can cancel with `/game colorduel cancel`; the cancellation is posted in the game thread
- You can't leave the room once the game has started; cancel instead

Games that finish normally count toward stats (`/game stats`, `/game rank colorduel`); a draw has no winner. Cancelled games don't count toward stats and have no "Play again" button.
