# Coup: Rules

For every command and button, see [[Coup commands|Coup-Commands]].

## Rooms and players

- The game needs **3-6 players**, bots included
- Each channel can run only one game at a time (of any kind)

## Setup

- The deck has **3 each** of Duke, Assassin, Captain, Ambassador and Contessa, 15 cards in total
- Everyone gets **2 face-down cards** (by DM) and **2 coins**; coin counts are public
- A random player goes first, then play continues in order

## Actions

On your turn, choose one action (you can't choose ones you can't afford; **with 10 or more coins you must Coup**):

| Action | Effect | Claimed role | Can be blocked |
|---|---|---|---|
| 💰 Income | Take 1 coin | – | No |
| 🤲 Foreign Aid | Take 2 coins | – | Anyone claiming Duke can block |
| 💥 Coup | Pay 7 coins; the target loses an influence | – | No |
| 👑 Tax | Take 3 coins | Duke | No |
| 🗡️ Assassinate | Pay 3 coins; the target loses an influence | Assassin | The target can block by claiming Contessa |
| 🏴‍☠️ Steal | Take 2 coins from the target | Captain | The target can block by claiming Captain or Ambassador |
| 🔄 Exchange | Draw 2 cards, then choose which cards to keep from them and your hand | Ambassador | No |

You have 60 seconds to choose an action; on timeout you take Income (with 10 or more coins, you Coup a random player).

## Challenges

- After an action or block that claims a role, everyone else has **20 seconds** to press "Challenge"; the first press counts
- If the challenged player **has** the card: they show it, the challenger loses an influence, the challenged player shuffles that card back into the deck and draws a new one, and the action goes ahead
- If the challenged player **doesn't have** the card: they lose an influence, and the action (or block) fails
- If an Assassination fails, the 3 coins paid are not refunded

## Blocks

- After Foreign Aid, Assassinate or Steal is declared (actions that claim a role must survive challenges first), players who can block have **20 seconds** to press a "Block with …" button
- A block is also a role claim, so **it can be challenged too**
- If the block stands, the action fails

## Losing influence

- Choose a card to reveal in your DM ("Reveal …" buttons, 30 seconds, random on timeout); revealed cards stay face up
- Once both of your cards are revealed, you're out

## Winning

- When only one player still has influence, the game ends, everyone's cards are revealed, and a "Play again" button appears

## 🤖 Bot players

- With 7 or more coins they Coup; with a Duke they take Tax, with an Assassin they Assassinate, with a Captain they Steal; otherwise they have a 30% chance of bluffing Duke for Tax
- Each time they have a 20% chance to challenge; they block when they hold a blocking card, and when assassinated with only one card left they bluff Contessa
