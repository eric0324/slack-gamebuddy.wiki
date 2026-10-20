# Exploding Kittens: Rules

## Setup

- 2-5 players; add bots if you are short on players
- The deck follows the original 56-card edition:

| Card | Count | Effect |
|---|---|---|
| 💣 Exploding Kitten | players − 1 | Draw one and you must use a Defuse; without one you are out |
| 🧯 Defuse | 6 | Used automatically when you draw an Exploding Kitten, then you put the kitten back into the deck |
| 🚫 Nope | 5 | Cancels a card someone just played (a Nope can be Noped) |
| ⚔️ Attack | 4 | End your turn without drawing; the next player takes 2 turns in a row |
| ⏭️ Skip | 4 | End 1 turn without drawing |
| 🙏 Favor | 4 | Pick a player; they choose a card to give you |
| 🔀 Shuffle | 4 | Shuffle the deck |
| 🔮 See the Future | 5 | Secretly look at the top 3 cards of the deck |
| 🌮 Tacocat, 🍉 Cattermelon, 🥔 Hairy Potato Cat, 🧔 Beard Cat, 🌈 Rainbow-Ralphing Cat | 4 each | No effect on their own; play a pair to use them |

- Dealing: each player gets 7 cards plus 1 Defuse. Leftover Defuses go back into the deck (only 2 with 2-3 players, all of them with 4-5 players), then the Exploding Kittens are shuffled in
- The first player is random; play then goes in seating order

## Your turn

The channel shows a table message: whose turn it is, how many cards are left in the deck, how many cards each player holds, and the cards played this turn.

1. Press "🃏 My hand" to see your hand (only you can see it). You may play **any number** of action cards (or none)
2. Finally press "🂠 Draw" to draw a card and end your turn

If you don't draw within 60 seconds, the bot draws for you.

### Pair of cats

Two **matching** cat cards can be played together: pick a player who has cards and **steal a random card** from them. Only cat cards can be paired, and the "three of a kind" and "five different cards" combos are not used.

### Favor

Pick a player who has cards. They privately get a menu to choose a card to give you; if they don't choose within 30 seconds, a random card is given.

### Attack

The player who plays Attack doesn't draw, and the next player takes **2 turns** in a row (drawing on each turn). If the attacked player plays another Attack, the turns pass to the next player, who also takes 2 turns (they don't stack). Playing Skip while attacked cancels only 1 of the turns.

## Nope (5 seconds)

After an action card or a pair of cats is played, the channel waits **5 seconds**, and anyone can press "🚫 Nope":

- If you have a Nope card, pressing it plays one Nope and cancels that card
- A Nope can be Noped too, and each Nope restarts the 5-second timer; with an odd number of Nopes the original card has no effect, with an even number it takes effect as usual
- Everyone can see the button; **if you press it without a Nope card, only you get a notice**, so nobody can tell who has a Nope
- The player who played the card can press it too (to Nope someone else's Nope)

## Drawing an Exploding Kitten

- With a Defuse: **one Defuse is used automatically**, then you secretly choose where to put the kitten back (Top, 2nd from top, 3rd from top, Bottom, Random). The position is not shown in the channel; if you don't choose within 30 seconds it goes to a random spot
- Without a Defuse: you are out and discard your whole hand

## End of the game

The last player who is not out wins; the rest are ranked by when they went out, with later eliminations ranked higher. Games with only human players count toward stats (`/game stats`, `/game rank kittens`).

## Bots

- When they don't know the top card, they play See the Future first
- When they know the top card is an Exploding Kitten, they play Attack, Skip, or Shuffle to dodge it
- With a pair of cats, they steal from the player with the most cards; otherwise they just draw
- They only play Nope when a card hurts them (being attacked, asked for a Favor, or stolen from)
- When asked for a Favor they give their least important card (cat cards first); after defusing they put the kitten back at random
