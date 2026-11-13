# In Sync: Rules

## Setup

- 2-8 human players, no bots
- 10 questions, each with 2-4 options
- Matching doesn't end the game early; you always play all 10 questions

## Picking a theme (30 seconds)

After the host presses "Start", the channel shows the player list and a rules summary, then 13 theme buttons. **Only the host can pick**:

| Theme | Questions | Notes |
|---|---|---|
| General Mix | 128 | Mixed from Daily Preferences, Friends, Food & Drink and Travel |
| Daily Preferences | 32 | |
| Friends | 32 | |
| Food & Drink | 32 | |
| Travel | 32 | |
| Movies | 32 | Themed questions, only used when this theme is picked |
| Music | 32 | Themed |
| Games | 32 | Themed |
| Football | 32 | Themed |
| Genshin Impact | 32 | Themed |
| Romance | 32 | Themed |
| Family | 32 | Themed |
| Coworkers & Classmates | 32 | Themed |

- The host can also type `/game sync theme <theme>`, e.g. `/game sync theme Food & Drink` (case doesn't matter); a wrong name gets a list of the available themes
- If nothing is picked within 30 seconds, the theme is General Mix
- Questions from the same theme won't repeat in the same channel, even across several games in a row: each game draws from what the last one left, and the theme is reshuffled only after every question has been used (or when the bot restarts)

## Each question

### 1. Answer (60 seconds)

The channel shows the question panel: the question number (N/10), the question, and one button per option:

- Press an option button to answer, or type `/game sync pick <number>`; numbers start at 1
- **No changes once you pick**: picking again is rejected
- The channel only shows "Answered N/M" and who is still answering, never what anyone picked before the reveal
- The answers are revealed as soon as everyone has answered; when 60 seconds are up, they are revealed with whatever answers are in

### 2. Reveal

The channel lists each option in order with the players who picked it (options nobody picked are listed too); players who didn't answer are listed under "No answer".

| Situation | Result |
|---|---|
| Everyone answered and picked the same option | 🎯 Everyone picked the same: counts as a match |
| Someone picked something different | No match |
| Someone didn't answer in time (even if everyone else matched) | No match |

The next question comes right after the reveal; after question 10 the game is scored.

## End of the game

After 10 questions, the channel announces:

- How many questions **everyone picked the same** (N/10)
- **Who is most in sync**: how many times each pair of players picked the same (only when both answered and picked the same option), highest first
- **Answer log**: one line per question with the question and who picked each option (players who didn't answer are left out)

The host can cancel any time with `/game sync cancel`; cancelled games don't count toward stats. Finished games count toward co-op stats, which only record games played and best score, with no wins or losses; the score is how many questions everyone picked the same (`/game stats`, `/game rank sync`).

When the game ends, a "Play again" button appears. Only players from the last game can press it; it opens a new room with the presser as host.
