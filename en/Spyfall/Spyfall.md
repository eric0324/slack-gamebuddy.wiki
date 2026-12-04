# Spyfall

Everyone knows this game's location (e.g. "Night Market") except one spy. Players take turns asking each other questions: the civilians try to find the spy, while the spy pretends to know the location and tries to figure it out from the answers. 4-10 players, about 10 minutes per game, bots can fill empty seats.

- **Roles**: 1 spy (maybe 2 with 7+ players); everyone else is a civilian (and each civilian has a role at the location, e.g. "Vendor"). With 5+ players, the 😵 Confused and 🔎 Informant special roles may show up
- **Locations**: 100 locations, 12 roles each
- **Fairness**: last game's spy won't be the spy again this game
- **Flow**: location sent by DM → 8 minutes of questions → vote to accuse one player, with a tiebreaker on ties
- **Winning**: civilians win if they catch the spy and the spy guesses the location wrong; the spy wins if the wrong person is accused, nobody is accused, or the spy guesses the location
- **Commands**: `/game spyfall new` to open a room, `/game spyfall start` to start; see the commands page for the full list

## Pages

- 📖 [[Rules|Spyfall-Rules]]: flow, special roles, voting, guessing the location, winning, and how bots play
- ⌨️ [[Commands|Spyfall-Commands]]: every command and button
