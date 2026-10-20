# Undercover: Rules

## Rooms and players

For every command and button, see [[Undercover commands|Undercover-Commands]].

- The game needs **4-12 players**, bots included
- A channel can only run one game at a time (of any kind)

## Roles

| Players | Civilian | Undercover | Mr. White |
|---|---|---|---|
| 4 | 3 | 1 | – |
| 5 | 4 | 1 | – |
| 6 | 4 | 1 | 1 |
| 7 | 5 | 1 | 1 |
| 8 | 6 | 1 | 1 |
| 9 | 6 | 2 | 1 |
| 10 | 7 | 2 | 1 |
| 11 | 8 | 2 | 1 |
| 12 | 9 | 2 | 1 |

The undercovers and Mr. White together are the **undercover side**.

## Words

- When the game starts, the bot draws a pair of similar words from the word list (e.g. "Milk / Soy Milk") and sends them to everyone by **DM**
- Civilians and undercovers only get "Your word is: X" and **don't know whether they're a civilian or the undercover**; work it out from everyone's descriptions
- Mr. White gets "You're Mr. White, so you didn't get a word" and has to bluff by listening to the others

## Each round

1. **Take turns describing**: a random player goes first, then players go in join order, **40 seconds** each, describing their word in one sentence; press "End turn" when done
2. **Vote**: once everyone has described, the vote starts right away, **60 seconds**; you can change your vote, and not voting counts as abstaining
3. **Elimination**: the player with the most votes is out, and their role (Civilian, Undercover, or Mr. White) is revealed, but **their word is not**
4. If nobody has won yet, the next round begins

### ⚔️ Tiebreaker
- If the top vote is tied, the tied players each describe again for **40 seconds**, in join order
- Then everyone votes again, but only for the tied players or to abstain, and **the tied players can't vote**
- If the tiebreaker vote is still tied (or everyone abstains), no one is out this round

### 🤔 Mr. White's guess
- When Mr. White is voted out, they have **60 seconds** to guess the civilian word: type `/game undercover guess <word>`
- A correct guess **wins the game for the undercover side**; a wrong guess or no guess and the game continues as normal
- Each Mr. White only gets one guess
- Matching ignores leading/trailing spaces and case

## Winning

- **Civilians win**: every undercover is out (even if Mr. White is still alive, the game ends immediately; with 2 undercovers, both must be out)
- **Undercover side wins**: living undercovers + Mr. White are equal to or more than the living civilians, **or** Mr. White guesses the civilian word
- When the game ends, both words are revealed along with everyone's role, word, and whether they survived, and a "Play again" button appears

## 🤖 Bots

- Bots show up with names like 🤖Sam and 🤖Carmen
- Civilian and undercover bots pick a description line for their word from the word list, avoiding repeats within a game where possible
- Mr. White bots say vague, generic lines
- Bots vote for a random player (never themselves, never abstaining); a Mr. White bot also guesses when voted out
