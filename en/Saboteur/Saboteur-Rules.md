# ⛏️ Saboteur: Rules

Follows the original Saboteur rules (first edition, no expansions). Differences from the physical game are listed at the end.

## Roles

Roles are dealt again every round. Role cards are prepared based on the player count, each player gets 1, and **1 extra card stays face down unused**, so nobody knows for sure how many Saboteurs there are (there might be none).

| Players | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 |
|---|---|---|---|---|---|---|---|---|
| 💣 Saboteurs | 1 | 1 | 2 | 2 | 3 | 3 | 3 | 4 |
| ⛏️ Gold-Diggers | 3 | 4 | 4 | 5 | 5 | 6 | 7 | 7 |

At the start of each round, the bot sends you your role by DM (e.g. "⛏️ Saboteur, round 2/3: you are a ⛏️ Gold-Digger"); you can also press "🎒 My hand" at any time. Only you know your role; Saboteurs don't know who their partners are. Roles are revealed at the end of the round.

## Cards

- **40 path cards**: 31 tunnels and 9 dead ends (dead ends have openings that don't connect to each other)
- **27 action cards**
  - Break a tool: Pick, Lantern, Cart, 3 each
  - Fix a tool: Pick, Lantern, Cart, 2 each; double fixes (Pick/Lantern, Pick/Cart, Lantern/Cart), 1 each
  - 6 Maps, 3 Rockfalls
- Hand size: 6 cards with 3-5 players, 5 with 6-7 players, 4 with 8-10 players

## The map

```
  A B C D E F G H I J K L M
1 . . . . . . . . . . . . .
2 . . . . . . . . . . . . .
3 . . . . . . . . . ┏━┛ . .
4 . . . . . . . . ┏━┛ . . .
5 . . S━━━━━╋━━━━━┛ . ? . .
6 . . . . . X . . . . . . .
7 . . . . . . . . . . ? . .
8 . . . . . . . . . . . . .
9 . . . . . . . . . . . . .
```

- `S` is the start (C5) and `?` is a face-down goal card (K3, K5, K7); one of them is the gold `$`, the other two are stone
- **An `X` is a dead end** (F6 above): the tunnel stops there and you can't build past it; cells with lines are tunnels; `.` is empty
- Dead ends in your hand show their shape (e.g. "┃ Dead end"); once on the map they're drawn as just `X`
- The map is always 13 columns × 9 rows

## On your turn

Do one thing, then draw 1 card if the deck isn't empty:

1. **Place a path card**: only in its original orientation or rotated 180° (`↻` on the button). Its openings must match the cards around it, and it must connect back to the start through tunnels (connecting behind a dead end doesn't count). Only legal positions are listed
2. **Play an action card**
   - Break a tool: play it on another player to break that tool. **Players with any broken tool can't place path cards**
   - Fix a tool: fix that broken tool for yourself or someone else; a double fix repairs one of the two
   - Map: secretly look at one face-down goal card; only you see the result (the channel only says which one you peeked at)
   - Rockfall: remove one path card from the map (not the start or goal cards)
3. **Discard a card**: face down, nobody sees which one

If you don't play within 60 seconds, the first card in your hand is discarded automatically. Once the deck is empty, nobody draws, and players with no cards left are skipped.

## Revealing goal cards

When a tunnel from the start reaches a goal card with an opening facing it, the goal card is flipped:

- 🪨 Stone: it turns to whichever orientation connects, and you can keep building from it
- 💰 Gold: **the Gold-Diggers win** and the round ends

If the deck is empty and everyone has played all their cards without reaching the gold: **the Saboteurs win**.

## Gold

28 gold nugget cards (16 × 1 gold, 8 × 2 gold, 4 × 3 gold), shared across the whole game.

- **Gold-Diggers win**: draw as many gold cards as there are players. Starting with the player who reached the gold (or the next Gold-Digger if that player is a Saboteur), Gold-Diggers take turns in seat order picking one card until they're all gone. Gold-Diggers with broken tools still get a share
- **Saboteurs win**: a lone Saboteur gets 4 gold; 2-3 Saboteurs get 3 gold each; 4 get 2 gold each; with no Saboteurs, nobody gets anything

## Winning

A game is 3 rounds. Each round starts with the player after whoever acted last in the previous round. After 3 rounds, the player with the most gold wins; ties are shared.

## Bot strategy

- **Gold-Digger bots**: fix their own broken tool first → place a path that brings the tunnel closer to the target goal → use a Map if they don't know where the gold is yet → otherwise discard a card (dead ends first)
- **Saboteur bots**: place a dead end as close to the target goal as possible → break other players' tools, starting with the next player → use a Rockfall on a tunnel within 3 cells of the goal → otherwise discard a card
- Target goal: the gold if they know where it is; otherwise the topmost goal card that's still face down and not known to be stone

## Differences from the physical game

- The map is limited to 13 × 9 cells (the physical game has no edges)
- Picking gold and gold totals are public (in the physical game gold cards are kept face down); Saboteurs' gold is added as a number instead of being made up from the remaining gold cards
