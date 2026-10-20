# No Thanks!: Rules

## Setup

- 3-7 players; use `addbot` to fill seats with bots
- The deck is the 33 cards **3-35**; after shuffling, **9 cards are removed unseen** (revealed only at the end), leaving 24 cards
- Starting chips per player:

| Players | Chips each |
|---|---|
| 3-5 | 11 |
| 6 | 9 |
| 7 | 7 |

- Chip counts are **secret**; only you can see yours with "👀 My chips"
- Seating follows the order players joined the room; the first player is random

## On your turn (60 seconds)

The channel shows the current card, how many chips are on it, how many cards are left in the deck, and the cards each player has taken. The player whose turn it is picks one:

| Choice | Description |
|---|---|
| 🙅 No thanks! | Put 1 chip on the card and pass to the next player |
| ✋ Take | Take the card and **all** the chips on it, flip the next card, and **it's still your turn** |

- With no chips left, you must take the card
- While a card goes around the table, the channel updates the same message instead of flooding the channel
- Timeout: if you have chips, you automatically say "no thanks"; otherwise you automatically take the card

## Scoring

- Your cards are grouped into runs, and **each run only counts its lowest card**
- Score = sum of the lowest card of each run − your chips
- Example: you took 5, 6, 7, 19, 30 and have 4 chips → 5 + 19 + 30 − 4 = **50 points**

## Winning

- The game ends when all 24 cards in the deck have been taken
- The **lowest score** wins; ties share the win
- At the end, everyone's cards, chips, score and rank are shown, along with the 9 cards removed at the start

## Tips

- A card that extends one of your runs adds almost nothing to your score, and you get the chips on it too
- Big cards nobody wants pile up chips; taking one at the right moment can be worth it
- The 9 removed cards are secret, so the card you need to complete a run may never show up
