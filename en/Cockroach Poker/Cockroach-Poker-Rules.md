# Cockroach Poker: Rules

## Setup

- 2-6 players; use `addbot` to fill seats with bots
- **64 cards**: 8 critters, 8 cards each: 🪳 Cockroach, 🐀 Rat, 🪰 Fly, 🦂 Scorpion, 🪲 Stink Bug, 🕷️ Spider, 🐸 Toad, 🦇 Bat
- The deck is shuffled and **all cards are dealt**; if it doesn't divide evenly, players earlier in the seating order get 1 extra card
- Only you know your hand (it's sent to you by DM at the start); how many cards each player holds and the cards in front of everyone are public
- Seating follows the order players joined the room; the first player is chosen at random

## Each round

### 1. Play a card (2 minutes)

The active player presses "🪳 Play a card" and picks, in a menu only they can see:

1. The card to pass (shows the critters in your hand and how many of each)
2. Who to pass it to (anyone but yourself, even a player with no cards left)
3. What to call it: any of the 8 critters, **you may lie**

The channel announces `A passed a card to B: "This is a 🪳 Cockroach"` without revealing the real card.

### 2. The receiver (2 minutes)

Choose one of three:

| Choice | Meaning |
|---|---|
| ✅ Yes, a … | You think the claim is true |
| ❌ Not a … | You think the claim is a lie |
| 👀 Peek & pass | Look at the card, then pass it to someone who **hasn't seen it yet** with a new claim (the same as the last one or different) |

- Once you peek, you can't answer; you must pass it on
- When everyone else has already seen the card (always the case with 2 players), you must answer yes or no

### 3. Reveal

- **Right guess** (said "yes" to a true claim or "no" to a lie): the card goes in front of **the last player who passed it to you**
- **Wrong guess**: the card goes in front of **the player who answered**
- Whoever gets the card starts the next round

## Timeouts

| When | The system does this for you |
|---|---|
| Playing a card | Picks a random card from your hand, passes it to a random other player, and tells the truth |
| Answering | Answers "It's not" |
| Passing after a peek | Passes to a random player who hasn't seen the card, keeping the previous claim |

## Winning and losing

- The player with **4 of the same critter** in front of them loses
- Or, if a card lands in front of you and you have no cards in hand on your turn, you lose
- There is only one loser; at the end the loser and everyone's cards in front of them are announced

## Tips

- Watch what's in front of everyone: if someone already has 3 Rats, passing them a card and saying "This is a Rat" will make them sweat
- If you already hold a lot of one critter, a claim of that critter is more likely a lie
- When a critter you're close to 4 of comes your way, Peek & pass lets you get rid of the hot potato
- Press "🃏 My hand" anytime to see your hand and the cards in front of you
