# Codenames

Red team vs. blue team. There are 25 word cards on the board, and only the two spymasters know which ones belong to their team. Each turn, the spymaster gives a clue of **one word plus a number** so their teammates can find their team's cards, while avoiding the other team's cards and the deadly assassin. 4-12 human players, about 15 minutes per game.

- **Teams**: players are randomly split into red and blue at the start, and each team gets a random spymaster
- **Flow**: spymaster gives a clue → teammates press word cards to reveal them → the other team's turn
- **Winning**: the first team to reveal all of its cards wins; the team that reveals the assassin loses immediately
- **Commands**: `/game codenames new` to open a room, `/game codenames start` to start, spymasters give clues with `/game codenames clue <word> <number>`

## Pages

- 📖 [[Rules|Codenames-Rules]]: the board, turn flow, and winning
- ⌨️ [[Commands|Codenames-Commands]]: every command and button
