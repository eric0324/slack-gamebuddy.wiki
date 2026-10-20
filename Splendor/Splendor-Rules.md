# 💍 Splendor: Rules

Follows the base game rules of the original Splendor (Space Cowboys, 2014), without Cities or other expansions. Differences from the physical game are listed at the end.

## Tokens

5 gem colors (White, Blue, Green, Red, Black) plus Gold (wild):

| Players | 2 | 3 | 4 |
|---|---|---|---|
| Each color | 4 | 5 | 7 |
| Gold | 5 | 5 | 5 |

Everyone starts with 0 tokens.

## Development cards

90 cards, following the original card list:

| Level | Cards | Per color | Points |
|---|---|---|---|
| Level 1 | 40 | 8 | 0-1 |
| Level 2 | 30 | 6 | 1-3 |
| Level 3 | 20 | 4 | 3-5 |

- Each card has a color, points and a cost. Once bought, it gives a permanent **bonus of 1** in its color
- Each level is shuffled separately with 4 cards face up; the rest form a deck (only its size is public)
- Cards on the panel are written like "1-2 Green 1 pt | White 4": position (level-slot), color, points, cost; an empty slot shows "(empty)"

## Nobles

10 nobles, 3 points each. Their requirements are bonuses (the colors of cards you've bought); tokens don't count:

- 4 each of two colors: Red/Green, Green/Blue, Blue/White, White/Black, Black/Red
- 3 each of three colors: Red/Green/Blue, Green/Blue/White, Blue/White/Black, White/Black/Red, Black/Red/Green

At the start, "number of players + 1" nobles are revealed and numbered "Noble 1", "Noble 2"… on the panel in the order they were revealed; the numbers stay fixed all game.

## On your turn

The first player is random, then play goes around the seats; one round is everyone taking one turn starting from the first player. On your turn, do **exactly one thing**:

1. **Take 3 different colors**: 1 gem of each. If fewer than 3 colors are left in the bank, take 1 of each available color
2. **Take 2 of the same color**: that color must have at least 4 in the bank before you take
3. **Reserve a card**: a face-up card or the top of any deck (a blind reserve that only you can see), and take 1 Gold (you can still reserve when Gold is gone). You can hold at most 3 reserved cards; reserved cards can only be bought, never discarded
4. **Buy a card**: buy a face-up card or one of your reserved cards

Actions you can't take don't appear in the menu.

## Paying for a card

- For each color you owe: cost − your bonus in that color (minimum 0)
- Pay with matching tokens first; Gold covers any shortfall. If you don't have enough Gold either, you can't afford it
- The system pays automatically by this rule, and the tokens go back to the bank
- When you buy a face-up card, its slot is refilled from the same level's deck (left empty if the deck runs out)

Example: you have a Blue bonus of 1 and tokens Blue 1, Gold 1, and you buy a card costing "Blue 3" → you owe Blue 2, so you pay Blue 1 and Gold 1.

## End of turn

After your action, in this order:

1. **Return tokens**: if you have more than 10 tokens (Gold included), return down to 10. You may return tokens you just took. Pick which ones to return, then confirm
2. **Noble visit**: when your bonuses meet a revealed noble's requirement, that noble visits automatically (+3 points). It isn't an action and can't be refused; at most 1 per turn, and if you qualify for several, the lowest-numbered one comes
3. **Check for game end** (see "Winning")

If you can't do any of the four actions on your turn (the bank is empty, you can't reserve, and you can't afford anything), the system skips you automatically.

## Timers

| When | Seconds | On timeout |
|---|---|---|
| Each turn | 90 | Your turn is skipped (no take, reserve or buy) and the channel shows "timed out and passes" |
| Returning tokens | 30 | Tokens are returned automatically: 1 at a time from the color you have most of (ties go White, Blue, Green, Red, Black), Gold last |

## Winning

- Score = points on purchased development cards + points from visiting nobles. Reserved cards and tokens don't score
- When someone has **15 points** at the end of their turn, the round continues to the last seat so everyone gets the same number of turns, then the game is scored. If the triggering player is in the last seat, scoring happens right away
- Highest score wins; ties go to the player with **fewer purchased development cards**; if that's tied too, they share the win (including everyone at 0 points)

## Bot strategy

Term: a card's "shortfall" is the sum over colors of "owed − matching tokens in hand" (minimum 0), minus the Gold in hand; a shortfall of 0 means affordable. Candidate cards are the face-up cards plus the bot's own reserved cards.

On a bot's turn, it does the first of these it can:

1. If it can afford a candidate card → buy the one with the most points (ties: the one that costs the fewest tokens)
2. Pick the candidate card with the smallest shortfall as its target (ties: more points)
3. If the bank still has gems → take gems: if the target is missing only one color, needs 2 or more of it, and the bank has 4 or more of that color → take 2; otherwise take 3 different colors, starting with colors the target needs and filling up with the colors the bank has most of
4. If it holds fewer than 3 reserved cards → reserve the target (if the target is already reserved, reserve the face-up card with the most points instead)
5. If it can do none of these, it is skipped automatically

When returning tokens, a bot first returns tokens its target doesn't need, then returns from the color it has most of, Gold last. Bots don't chase nobles or block other players.

## Differences from the physical game

- **Auto-pay**: matching tokens first, Gold only when short (in the original you may choose to pay with Gold)
- **Automatic noble choice**: if you qualify for several nobles, the lowest-numbered one visits (in the original the player chooses)
- If fewer than 3 colors are left in the bank, "Take 3 different colors" takes 1 of each available color (the original rules are unclear; this follows the common reading)
- **Anti-stall** (not in the original):
  - If everyone passes for a full round in a row (timeouts and automatic skips both count), the game is scored immediately
  - If nobody has reached 15 points by the end of **round 50**, the game is scored immediately
- Default timeout behavior: 90 seconds to act, then skipped; 30 seconds to return tokens, then returned automatically
