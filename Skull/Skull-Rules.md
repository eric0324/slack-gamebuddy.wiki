# Skull: Rules

## Setup

- 3-6 players; use `addbot` to fill seats with bots
- Everyone has **4 discs**: 3 🌹 Roses and 1 💀 Skull. Only you know what's in your hand and what you placed
- Seating follows the order players joined the room; the first player of round 1 is random

## Each round

### 1. Place your first disc (everyone at once, 2 minutes)

- Everyone presses "🃏 Place" and picks a disc from a menu only they can see, placing it face down on their mat
- The channel only says "someone placed a disc", never which one
- The round moves on as soon as everyone has placed; when time runs out, a Rose is placed for anyone who hasn't

### 2. Place another disc or start a challenge (2 minutes each)

Starting with the first player, the player whose turn it is picks one:

| Choice | Description |
|---|---|
| 🃏 Place another | Only if you still have discs in hand; goes on top of your mat |
| 📢 Challenge | Bid a number N (1 to the number of discs on the table): "I can flip N Roses" |

- A player with no discs in hand must start a challenge
- Timeout: with discs in hand, a Rose is placed automatically; with none, a bid of 1 is made

### 3. Bidding (2 minutes each)

- Once someone has bid, **no more discs can be placed**
- Take turns: bid a higher number (up to the number of discs on the table), or "🙅 Pass"
- Players who pass are skipped for the rest of the round; a timeout counts as passing
- When everyone else has passed, or someone bids the total number of discs on the table, the highest bidder becomes the **challenger**

### 4. Flipping (2 minutes each)

- The challenger must **flip all the discs on their own mat first** (done automatically)
- If that's not enough, the challenger picks one player at a time and flips the top unflipped disc on that player's mat
- Reach N Roses → **the challenge succeeds**; flip any Skull along the way (including your own) → **the challenge fails**
- Timeout: a random player is picked to flip

## Success and failure

- **Success**: the challenger gains a win and starts the next round
- **Failure**: everyone takes their discs back, then **1 random disc** is taken from the challenger. The channel only says they lost a disc, not whether it was a Rose or the Skull; only the challenger finds out, by DM
  - A player with no discs left is out
  - The challenger starts the next round; if they're out, the owner of the Skull starts; if they were knocked out by their own Skull, the next player in seating order starts

## Tips

- Placing your Skull can trap a bidder, but it means you can never be the challenger yourself (you'd flip your own Skull first)
- Press "👀 My discs" any time to see what's in your hand and on your mat

## Winning

- The first player to win **2 challenges** wins
- Or, the last player with discs wins
