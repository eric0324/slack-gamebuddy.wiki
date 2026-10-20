# Avalon

The knights of King Arthur (good) must complete quests, but Minions of Mordred (evil) are hiding among them. Everyone takes turns speaking, a leader picks a team for each quest, and the evil players secretly sabotage quests. Unlike Werewolf, **nobody is eliminated** — everyone plays from start to finish. 5-10 players, about 20-30 minutes per game; bots can fill empty seats.

- **Roles**: good has Merlin, Percival and Loyal Servants of Arthur; evil has the Assassin, Morgana and Minions of Mordred
- **Flow**: roles sent by DM → take turns speaking → the leader picks the team → everyone votes → team members secretly play quest cards; repeat until one side wins
- **Winning**: 3 successful quests puts good ahead, but if the Assassin strikes Merlin, evil steals the win; 3 failed quests or 5 rejected teams in a row means evil wins
- **Commands**: `/game avalon new` to open a room, `/game avalon start` to begin; almost everything after that uses buttons

## Pages

- 📖 [[Rules|Avalon-Rules]]: roles, team sizes, how each round works, the assassination, winning, and bot behavior
- ⌨️ [[Commands|Avalon-Commands]]: all commands and buttons
