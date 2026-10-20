# Liar's Dice

Everyone secretly rolls 5 dice, then players take turns bidding "there are at least N dice showing X on the table". The next player must bid higher, or call liar if they think it's a bluff. The loser loses a die; run out of dice and you're out. The last player with dice wins. 2-8 players, about 10 minutes per game, bots can fill empty seats.

- **Flow**: dice sent by DM → take turns bidding → someone calls liar → reveal all dice → next round
- **Special rule**: 1s are wild, unless someone has bid 1s this round
- **Commands**: `/game liarsdice new` to open a room, `/game liarsdice start` to start, `/game liarsdice bid <quantity> <face>` to bid

## Pages

- 📖 [[Rules|Liar's-Dice-Rules]]
- ⌨️ [[Commands|Liar's-Dice-Commands]]
