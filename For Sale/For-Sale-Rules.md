# 🏠 For Sale: Rules

Follows the original For Sale rules (Stefan Dorra, Eagle-Gryphon 2017 English rulebook). Differences from the physical game are listed at the end.

## Cards and coins

- **30 property cards**: one each of 1-30. A single one is shown as "Property 17"; several are listed as "🏠 On the table: 4, 12, 21, 30"
- **30 checks**: two $0 checks and two each of $2,000, $3,000 … $15,000 (no $1,000)

Depending on the player count, some cards are removed at random (which ones is kept secret), and everyone gets starting coins:

| Players | Properties removed | Checks removed | Cards used | Cards per round (rounds) | Starting coins |
|---|---|---|---|---|---|
| 3 | 6 | 6 | 24 | 3 (8 rounds) | $18,000 |
| 4 | 2 | 2 | 28 | 4 (7 rounds) | $18,000 |
| 5 | 0 | 0 | 30 | 5 (6 rounds) | $14,000 |
| 6 | 0 | 0 | 30 | 6 (5 rounds) | $14,000 |

Both phases have the same number of rounds.

## Phase 1: Buying properties

Each round, as many properties as there are players are revealed and laid out from lowest to highest. Starting with the start player and going around the table, on your turn you either:

- **Bid**: your bid is your total bid for this round. It must be higher than the current high bid (at least $1,000 if nobody has bid yet) and can't exceed your remaining coins
- **Pass**: immediately take the **lowest** property on the table and get back half of your bid this round (rounded down to the nearest $1,000); the rest goes to the bank. You won't get another turn this round. Passing without bidding takes the lowest property for free

When only one player hasn't passed, they take the last (highest) property on the table and pay their full bid ($0 if they never bid). They start the next round; the start player for round 1 is chosen at random.

Example: A bids $3,000 and then passes, and the lowest property on the table is Property 4 → A takes Property 4, gets back $1,000 and pays $2,000 to the bank.

Coins are only paid when the round is settled, not while bidding. Phase 1 ends when all properties are sold; each player privately receives a list of their properties and remaining coins. Leftover coins are kept for final scoring.

## Phase 2: Selling properties

Each round, as many checks as there are players are revealed, shown from highest to lowest. Everyone **secretly picks a property from their hand at the same time**:

- Only you can see your pick, and you can change it before the reveal; the channel only shows "Chosen N/M"
- As soon as everyone has picked, the cards are revealed: the highest property takes the highest check, the second highest takes the second highest check, and so on (property numbers never repeat, so there are no ties)
- Sold properties are out of the game
- In the last round, when everyone has only one property left, that property is revealed automatically with no need to pick

Example: the checks are $15,000, $9,000, $4,000, $0. A plays Property 25, B plays Property 3, C plays Property 18 and D plays Property 30 → D gets $15,000, A gets $9,000, C gets $4,000 and B gets $0.

## Timers

| When | Seconds | On timeout |
|---|---|---|
| Each turn in phase 1 | 30 | Counts as a pass (takes the lowest property and gets half the bid back as usual); the board shows "timed out, auto-pass" |
| Each round in phase 2 | 45 | Automatically plays your **lowest** property; the reveal shows "timed out, sold the lowest" |

Opening the "🔢 Other amount" menu does not reset the timer.

## Public and secret information

| Information | Who can see it |
|---|---|
| Every bid, which property a passing player takes and how much they get back, what the last player pays | Channel |
| Remaining coins, properties in hand | Only you ("💰 My status") |
| Your pick in phase 2 | Only you until the reveal |
| Checks won each round | Public at the reveal; running totals are only shown in "💰 My status" and at the end |

## Winning

After the last round is revealed, each player's score is **total checks + leftover coins**. The highest score wins; ties go to the player with more leftover coins; if that's also tied, those players share the win.

## Bot strategy

- **Bidding**: limit = (highest property number on the table − lowest property number) ÷ 5, rounded down, capped by their remaining coins (in $1,000s). If the current high bid + 1 is within the limit, they bid "current high + $1,000"; otherwise they pass
  - Example: with 🏠 On the table: 4, 12, 21, 30, the limit is 5; when the current high is $3,000 the bot bids $4,000, and when it is $5,000 the bot passes
- **Selling**: if the highest check this round is ≥ $12,000, they play their highest property; otherwise their lowest. Bots pick as soon as the round starts and count as "Chosen"

## Differences from the physical game

- The start player for round 1 is random (the original has "whoever lives in the biggest house" bid first)
- If scores and leftover coins are both tied, those players share the win (the original doesn't say)
- In the last round of phase 2, when everyone has only one property left, it's revealed automatically (same result as the original, just one less wait)
- Default timeout behavior: 30 seconds when bidding counts as a pass, 45 seconds when selling plays your lowest property
- Only you can see your remaining coins and properties (in the physical game others might catch a glimpse)
