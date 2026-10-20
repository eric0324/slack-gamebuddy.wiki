# 🏘️ Machi Koro: Rules

Follows the original Machi Koro base game + Harbor Expansion rules, without Millionaire's Row or other expansions. Differences from the physical game are listed at the end.

## Setup

- Everyone starts with 3 coins, 1 Wheat Field, 1 Bakery and a City Hall that is already built
- The bank has unlimited coins; everyone's coins, establishments and landmarks are public
- Round 1 starts with a random player, then play goes around the seats (the order players joined the room); one round is everyone taking one turn

## Establishments

25 kinds in four colors:

- **Blue**: pays from the bank on anyone's roll
- **Green**: pays from the bank only on your own roll
- **Red**: takes coins from the roller when someone else rolls
- **Purple**: activates only on your own roll; at most 1 of each per player

| Color | Establishment | Cost | Roll | Effect | Type |
|---|---|---|---|---|---|
| Blue | Wheat Field | 1 | 1 | Get 1 coin | Wheat |
| Blue | Ranch | 1 | 2 | Get 1 coin | Cow |
| Blue | Flower Orchard | 2 | 4 | Get 1 coin | Wheat |
| Blue | Forest | 3 | 5 | Get 1 coin | Gear |
| Blue | Mackerel Boat | 2 | 8 | Get 3 coins, only if you have the Harbor | Boat |
| Blue | Mine | 6 | 9 | Get 5 coins | Gear |
| Blue | Apple Orchard | 3 | 10 | Get 3 coins | Wheat |
| Blue | Tuna Boat | 5 | 12-14 | Only if you have the Harbor: the system rolls 2 more dice for the roller, and each Tuna Boat gets that many coins (rolled once per settlement and shared by all Tuna Boats) | Boat |
| Green | Bakery | 1 | 2-3 | Get 1 coin | Bread |
| Green | Convenience Store | 2 | 4 | Get 3 coins | Bread |
| Green | Flower Shop | 1 | 6 | Get 1 coin per Flower Orchard you own | Bread |
| Green | Cheese Factory | 5 | 7 | Get 3 coins per Ranch you own | Factory |
| Green | Furniture Factory | 3 | 8 | Get 3 coins per Forest and Mine you own | Factory |
| Green | Fruit and Vegetable Market | 2 | 11-12 | Get 2 coins per Wheat Field, Flower Orchard and Apple Orchard you own | Fruit |
| Green | Food Warehouse | 2 | 12-13 | Get 2 coins per red establishment you own | Factory |
| Red | Sushi Bar | 4 | 1 | Take 3 coins, only if you have the Harbor | Cup |
| Red | Cafe | 2 | 3 | Take 1 coin | Cup |
| Red | Pizza Joint | 1 | 7 | Take 1 coin | Cup |
| Red | Hamburger Stand | 1 | 8 | Take 1 coin | Cup |
| Red | Family Restaurant | 3 | 9-10 | Take 2 coins | Cup |
| Purple | Stadium | 6 | 6 | Take 2 coins from each other player | Major |
| Purple | TV Station | 7 | 6 | Pick another player and take 5 coins from them | Major |
| Purple | Business Center | 8 | 6 | Trade one non-purple establishment with another player (optional) | Major |
| Purple | Publisher | 5 | 7 | Take coins from each other player equal to their number of Cup and Bread establishments | Major |
| Purple | Tax Office | 4 | 8-9 | Take half the coins (rounded down) of each other player with 10 or more | Major |

- 6 of each non-purple establishment; for purple establishments, as many of each as there are players
- When taking coins from someone who doesn't have enough, you take what they have
- If a player owns several copies of an establishment, each copy pays out separately

## Landmarks

| Landmark | Cost | Effect |
|---|---|---|
| City Hall | Built at start | If you have 0 coins when you reach the buy step, take 1 coin from the bank |
| Harbor | 2 | On a roll of 10 or more, you may add 2 |
| Train Station | 4 | You may roll 1 or 2 dice |
| Shopping Mall | 10 | Your Cup (red) and Bread (Bakery, Convenience Store, Flower Shop) establishments each earn 1 more coin |
| Amusement Park | 16 | If you roll doubles with 2 dice, take another turn after this one |
| Radio Tower | 22 | Reroll once per turn |
| Airport | 30 | If you buy nothing this turn, take 10 coins from the bank |

**The first player to build all 6 landmarks (Harbor, Train Station, Shopping Mall, Amusement Park, Radio Tower, Airport) wins immediately** (City Hall doesn't count).

## Market

At the start, all establishments (except the starting Wheat Fields and Bakeries) are shuffled into one deck and revealed one by one, stacking duplicates, until the market has **10 different kinds**. You can only buy what's in the market; when a kind sells out, the market is immediately refilled to 10 kinds from the deck, until the deck runs out.

## On your turn

1. **Roll**: roll 1 die; with the Train Station you may roll 2 (added together)
2. **Reroll**: with the Radio Tower you may "Keep" or "Reroll", once per turn; the new roll counts
3. **Harbor +2**: with the Harbor and a roll of 10 or more, you may add 2 (making 11-14). Doubles are judged by the two dice alone
4. **Settle**, in order:
   1. **Red**: starting with the player before the roller and going backward around the seats, each collects in turn; once the roller is down to 0 coins, the rest get nothing
   2. **Blue and green**: everyone's blue, and the roller's own green
   3. **Purple**: the roller's own purple, in the order Stadium → TV Station → Business Center → Publisher → Tax Office; TV Station and Business Center pause for your choice
5. **Buy**: buy 1 establishment from the market, build 1 landmark, or buy nothing. Things you can't afford don't appear; you can't buy a purple establishment you already own

With the Amusement Park, if you rolled 2 dice and the two dice you kept show the same number, you take another turn after this one (rolling doubles again in the extra turn gives another one; extra turns don't count as rounds). Building your last landmark wins immediately, with no extra turn.

## Timers

Each turn has 60 seconds shared by the whole turn (moving to the next step doesn't reset it). If a human player hasn't finished in time, the system finishes the turn from the current step and the channel shows "@player timed out; the system finishes this turn":

| Step | On timeout |
|---|---|
| Roll | Roll 1 or 2 dice by the bot rules |
| Reroll | Don't reroll |
| Harbor | By the bot rules |
| TV Station | Pick the opponent with the most cash |
| Business Center | No trade |
| Buy | Buy nothing (the Airport still pays 10 coins) |

## Winning

- When someone builds all 6 landmarks, they win immediately without finishing the round
- If nobody has won by the end of **round 30** (after the last player's turn and any extra turns), the player with the most landmarks (not counting City Hall) wins; ties go to the most cash, and if still tied, they share the win. From round 25, the panel shows "Round N/30"

## Bot strategy

"Income from this roll" means the coins the bot itself would get from its blue, green and purple establishments if the roll were settled (not subtracting coins taken by red; TV Station counts as 5 coins, Business Center as 0).

- **Roll**: if it has the Train Station and a blue or green establishment whose rolls are all 7 or higher → roll 2 dice; otherwise roll 1
- **Reroll**: if it has the Radio Tower and this roll gives it no income → reroll; otherwise keep
- **Harbor**: if +2 gives it more income than not adding → +2; otherwise don't
- **TV Station**: pick the other player with the most cash (ties: the first one in seat order starting after itself)
- **Business Center**: never trades
- **Buy**, doing the first of these it can:
  1. If it can afford a landmark it hasn't built → build the cheapest one
  2. If it has fewer than 10 establishments (including the starting Wheat Field and Bakery) → buy the most expensive "useful" establishment it can afford from the market (ties: the one listed first in the market). "Useful": a purple establishment it doesn't own yet; Mackerel Boat, Tuna Boat and Sushi Bar only with the Harbor; without the Train Station, establishments whose rolls are all 7 or higher don't count
  3. Otherwise → buy nothing

## Differences from the physical game

- **Round 30 limit**: not in the original; added to guarantee the game ends. At the limit, compare landmarks, then cash
- The number of each purple establishment equals the number of players (the base game has 4, the Harbor edition 5), so purple cards don't clog the market in smaller games; with fewer players, purple is rarer than in the original
- 60 seconds per turn; on timeout the system finishes the turn as in the table above
- When one roll of 6 activates several purple establishments, the order is fixed as Stadium → TV Station → Business Center (the original doesn't specify)
- Flower Orchard counts as Wheat, Flower Shop as Bread, and Tuna Boats share one roll per settlement: no first-hand source was found for these, so they follow community references
