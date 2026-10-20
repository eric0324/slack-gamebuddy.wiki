# Liar's Dice: Rules

For every command and button, see [[Liar's Dice commands|Liar's-Dice-Commands]].

## Rooms and players

- The game needs **2-8 players**, bots included
- A channel can only run one game at a time (of any kind)

## Dice

- Everyone starts with **5 dice**
- At the start of each round, everyone who still has dice rerolls, and the bot tells you your own dice by **DM**
- The channel only shows how many dice each player has left and the total, never the faces

## Bidding

- A random player bids first in round 1; after that, **the loser of the previous round** bids first (or the next player, if the loser is out)
- On your turn, type `/game liarsdice bid <quantity> <face>`, meaning "across everyone's dice, there are at least N dice showing X"
- A new bid must be **higher than the last one**:
  - a higher quantity (any face), or
  - the same quantity with a higher face, where faces rank **2 < 3 < 4 < 5 < 6 < 1**
- You have **60 seconds** per turn; on timeout, you automatically call liar if someone has already bid, or bid "1 × 2" if nobody has bid this round

## Calling liar

- On your turn, if you think the last bid is a bluff, press "**Liar!**"
- All dice are revealed and the bid face is counted:
  - **1s are wild** and count as any face
  - but if **someone has bid 1s** this round, 1s are no longer wild
- If the actual count is **greater than or equal to** the bid, the caller loses; otherwise the bidder loses
- The loser **loses one die**; run out of dice and you're out

## Winning

- When only one player still has dice, the game ends, that player wins, and a "Play again" button appears

## 🤖 Bots

- Bots use their own dice to estimate the expected count on the table
- If the last bid exceeds the expected count by more than 1, they call liar; otherwise they bid the next higher bid on the face they have the most of
