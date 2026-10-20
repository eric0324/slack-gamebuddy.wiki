# Codenames: Rules

For every command and button, see [[Codenames commands|Codenames-Commands]].

## Rooms and players

- The game needs **4-12 human players** and **doesn't support bots** (spymasters need to understand the words to give clues)
- A channel can only run one game at a time (of any kind)

## Teams and the board

- At the start, players are randomly split into 🟥 Red and 🟦 Blue (team sizes differ by at most 1), and each team gets a random **spymaster**; everyone else is an operative
- A random team goes first
- A 5×5 board of word cards is posted in the channel, and each card is a button:

| Type | Cards |
|---|---|
| First team's cards | 9 |
| Second team's cards | 8 |
| ⬜ Bystanders | 7 |
| 💀 Assassin | 1 |

- Both spymasters get the **key** by DM, showing what type every card is; operatives can't see it
- When a card is revealed, the board message updates in place to show its color

## Each turn

1. **The spymaster gives a clue** (2 minutes): type `/game codenames clue <word> <number>`, for example `clue fruit 2`, meaning "2 cards on the board related to fruit are ours"
   - The clue must be **one word** (no spaces) and **can't be a word on the board that hasn't been revealed** (case doesn't matter)
   - The number is 1-9
   - If no clue is given within 2 minutes, the turn passes to the other team
2. **Operatives guess** (3 minutes): after discussing in the channel, **any operative** can press a word card to reveal it (whoever presses first counts); spymasters can't press
   - Reveal **your own team's card**: you can keep guessing, up to "clue number + 1" cards
   - Reveal a **bystander**: your turn ends
   - Reveal **the other team's card**: your turn ends, and you've revealed one of their cards for them
   - Reveal **the assassin**: you lose the game immediately
   - After at least one guess, you can press "End guessing" to stop early; the turn also ends when the 3 minutes run out
3. The other team's turn

Tip: the extra "+1" guess can be used to catch up on cards you missed in earlier turns.

## Winning

- **The first team to reveal all of its cards wins** (even if the other team accidentally revealed some for you)
- **The team that reveals the assassin loses immediately**
- When the game ends, the whole board is revealed and a "Play again" button appears
