# Love Letter: Rules

## Setup

- 2-6 players; bots count as players
- The deck has 21 cards (see below) and is reshuffled every round
- Each round, **1 card is set aside face down** (hidden for the round); in a **2-player game**, **3 more cards are set aside face up**
- Everyone gets **1 card**, sent to you by DM
- A random player starts round 1; after that, the previous round's winner starts

## Cards

| Value | Card | Count | Effect |
|---|---|---|---|
| 0 | Spy | 2 | No immediate effect; at the end of the round, if you are the **only** player still in who played (or discarded) a Spy, gain 1 extra token |
| 1 | Guard | 6 | Choose another player and guess their card (not Guard); if you're right, they're out |
| 2 | Priest | 2 | Look at another player's hand (sent to you privately) |
| 3 | Baron | 2 | Secretly compare hands with another player; the lower card is out, a tie does nothing |
| 4 | Handmaid | 2 | Until your next turn, other players' effects can't target you |
| 5 | Prince | 2 | Choose a player (yourself allowed) to discard their hand (no effect) and draw a new card; if the deck is empty they take the face-down card |
| 6 | Chancellor | 2 | Draw 2 cards, keep 1 of them or your hand, and put the rest on the bottom of the deck |
| 7 | King | 1 | Trade hands with another player |
| 8 | Countess | 1 | No effect; you **must** play the Countess if you also hold the King or a Prince |
| 9 | Princess | 1 | If you play or discard her, you're out (the bot won't let you play her on purpose) |

## Your turn

1. Draw 1 card so you hold 2 (your Handmaid protection ends now)
2. Press "🃏 Play" and choose a card; pick a target if it needs one, and a guess for the Guard
3. The played card is public and its effect is announced in the channel (what the Priest sees and the Baron's comparison are only sent to the players involved)
4. Each turn has **2 minutes**; on time out the bot plays your lower card with a random target and guess. Choosing with the Chancellor also has 2 minutes; on time out you keep your original card

- If every other player is protected by a Handmaid, cards that need a target are played with no effect; the Prince can then only target yourself
- A player who is out reveals their hand and is skipped for the rest of the round

## End of a round

- **Only 1 player left**: they win the round
- **The deck runs out**: everyone still in reveals their hand; the highest card wins, and ties all win
- Each winner gets 1 💌 token of affection; the Spy bonus is separate (it can go to the same player)

## Winning

| Players | Tokens needed |
|---|---|
| 2 | 6 |
| 3 | 5 |
| 4 | 4 |
| 5-6 | 3 |

The game ends after a round in which someone reaches the target. If several players reach it at once, the one with the most tokens wins; if still tied, they all win.

## Tips

- Press "📜 Discards" to see how many of each card haven't appeared yet — it makes Guard guesses much easier
- If a Priest has seen your hand, expect a Guard aimed at you next turn
- Holding the Princess is safe, but watch out for the Prince
