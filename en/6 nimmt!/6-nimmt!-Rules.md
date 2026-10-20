# 6 nimmt!: Rules

## Cards

- One each of 1-104, 104 cards in total
- Each card has 1-7 🐮 bullheads. The more bullheads, the worse:

| Card | Bullheads |
|---|---|
| 55 | 7 |
| Multiples of 11 (11, 22, …, 99) | 5 |
| Multiples of 10 (10, 20, …, 100) | 3 |
| Multiples of 5 (5, 15, …, 95) | 2 |
| Everything else | 1 |

## Setup

- 2-10 players; add bots if you're short
- Each round the deck is reshuffled, everyone gets **10 cards** (sent by DM), and 4 cards are turned up as the first card of **rows 1-4**

## Each turn

### 1. Pick at the same time (2 minutes)

- Press "🃏 Pick a card" in the channel to get buttons for your hand that only you can see. Press one to pick it; you can change it until the reveal
- The channel message shows "Picked N/M" and who is still picking (but not who picked what)
- As soon as everyone has picked, the cards are revealed. Anyone who hasn't picked when time runs out automatically plays their **lowest** card

### 2. Placing (automatic)

After the reveal, cards are placed one at a time **from lowest to highest**:

1. A card goes after the row whose last card is lower than it and closest to it
   - For example, if the rows end in 12, 35, 48 and 90, a 40 goes on the 35 row
2. If it would be the **6th card** in that row → you take the first 5 cards (their bullheads count against you), and your card becomes the first card of that row
3. If it is **lower than the last card of every row** → you choose a row to take (press a button within 60 seconds), and your card becomes the first card of that row
   - On timeout, for bots, or if the card was auto-played on timeout → the row with the fewest bullheads is taken automatically

After each turn the bot shows the four rows, each row's bullheads, and everyone's total bullheads.

## Rounds and winning

- A round ends when all 10 cards have been played
- At the end of a round, if anyone has **66 or more bullheads** → the game ends and **the player with the fewest bullheads wins** (ties share the win)
- If nobody has reached 66 → reshuffle and play another round

## Tips

- When a row already has 5 cards, avoid playing a card that would land on it
- Low cards are risky, but when your card is lower than every row you get to pick the cheapest row to take, which can be a good deal
- Everyone plays at once, so a spot you think is safe may get filled by someone else's card first
