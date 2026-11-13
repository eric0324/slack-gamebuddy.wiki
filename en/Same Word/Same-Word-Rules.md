# Same Word: Rules

## Setup

- 3-10 human players, no bots
- A co-op game: the whole team shares one score, with no individual winners
- Rounds are played one at a time, up to 10 rounds

## Each round

### 1. Write (90 seconds)

The channel shows the writing board (round N/10) and a "✍️ Write" button:

- Round 1: think of any word to start, anything goes
- From round 2: the board lists the word each player wrote last round. Find what links them and write the word you think everyone will write
- Press "✍️ Write" to open a window and write your word, or type `/game sameword word <word>`
- Words are 1-20 characters; words made only of symbols or spaces are rejected
- **You can change your word until the reveal**: sending again replaces it
- The channel only shows "Written N/M" and who is still writing, never other players' words before the reveal
- Words are revealed as soon as everyone has written; when 90 seconds are up, the words written so far are revealed

### 2. No repeated words

A word revealed in any earlier round (no matter who wrote it) can't be written again. Sending one is rejected with a note that it has already come up, and the word you already sent this round stays as it was. Full-width/half-width characters, upper/lower case, spaces and punctuation don't matter when comparing ("iPhone" = "ｉｐｈｏｎｅ").

Writing the same word as others in the same round is of course fine; that's the goal.

### 3. Reveal and automatic match

The channel shows everyone's word in player order; anyone who didn't write is marked "(no word)".

If **everyone wrote a word** and they are all **written the same**, your minds meet automatically: full-width/half-width characters, upper/lower case, spaces and punctuation don't matter ("Newton" = "new ton!"). Containing another word isn't enough: "fries" and "french fries" are spelled differently, so they don't match automatically.

### 4. Host decides (30 seconds)

If everyone wrote a word but there was no automatic match, the reveal message gets two buttons that only the host can press:

- "🤝 Count as same" (or `/game sameword same`): the words mean the same thing, so this round counts as a match and the game ends
- "➡️ Next round" (or `/game sameword next`): this round doesn't count, go to the next round
- If the host presses nothing for 30 seconds, the next round starts automatically

**A round where someone didn't write can't be a match, and the host doesn't get to decide**: the next round starts right after the reveal.

## Scoring and end of the game

| Situation | Team score |
|---|---|
| Minds meet in round N (automatically or by the host) | 11 − N points (10 in round 1, 1 in round 10) |
| No match after round 10 | 0 points |

At the end, the channel announces the result (the round you met in and the word, or no match), the team score, and the whole game's **word trail**: one line per round with everyone's words in player order ("—" for no word), without names.

As a co-op game, only games played and best score are recorded, not wins or losses (`/game stats`, `/game rank sameword`). The host can cancel any time with `/game sameword cancel` (not recorded).

After the game, a "Play again" button appears. Only players from the last game can press it; it opens a new empty room with the presser as host, and everyone else has to join again.
