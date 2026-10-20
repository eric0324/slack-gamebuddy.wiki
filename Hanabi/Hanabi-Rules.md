# Hanabi: Rules

For every command and button, see [[Hanabi Commands|Hanabi-Commands]].

## Rooms and players

- The game needs **2-5 human players** and **does not support bots**
- A channel can only run one game at a time (of any kind)

## The deck

- Five colors (red, yellow, green, blue, white); each color has **1 ×3, 2 ×2, 3 ×2, 4 ×2, 5 ×1**, 50 cards in total
- With 2-3 players everyone gets **5 cards**; with 4-5 players everyone gets **4 cards**
- You start with **8 hint tokens** and **0 misfires**; a random player goes first, then turns follow join order

## Peek

- Every turn message in the channel has a "👀 Peek" button that any player can press
- Only you see the result: **everyone else's hand**, plus **what you know about each of your own cards** (for example "Card 2: Red?")
- You never see the actual cards in your own hand

## Discard pile

- Every turn message in the channel has a "🗑️ Discards" button that anyone can press at any time (spectators too)
- Only you see the result: cards that were discarded or misfired, one line per color, numbers in ascending order (for example "🟥 1 3")
- Check it before discarding so you don't throw away the last copy of a card (each color has three 1s, two each of 2-4, and only one 5)

## Each turn (2 minutes)

On your turn, choose one action:

### Play
- Press "Play #N". If the card is the next number for its color (for example red is at 2 and the card is a red 3), it goes onto the fireworks
- Completing a color with its 5 gives back 1 hint token, if you have fewer than 8
- If it doesn't fit, you get **1 misfire** and the card goes to the discard pile

### Discard
- Press "Discard #N" to gain 1 hint token
- You can't discard while you already have 8 hint tokens

### Give a hint
- Press "💡 Give a hint" → pick a player → pick a color or number (only ones in their hand are listed); it costs 1 hint token
- You can also type a command, such as `/game hanabi hint @someone red` or `/game hanabi hint @someone 3`
- The hint tells that player **every** card in their hand of that color or number, for example "cards 1, 3 are red"
- A hint must **point to at least one card**, and you can't hint yourself

After playing or discarding, you draw a card from the deck to the end of your hand. If you do nothing for 2 minutes: with fewer than 8 hint tokens your first card is discarded; with 8 tokens the next player gets a random hint.

## End of the game and scoring

- **3 misfires**: the fireworks explode and the score is **0**
- **All five colors reach 5**: a perfect **25 points**
- **The deck runs out**: everyone, including the player who drew the last card, gets one more turn; the score is the sum of the highest card in each color

| Score | Rating |
|---|---|
| 0-5 | Horrible |
| 6-10 | Mediocre |
| 11-15 | Honorable |
| 16-20 | Excellent |
| 21-24 | Amazing |
| 25 | Legendary |
