# Herd Mentality: Rules

## Setup

- 4-12 human players, no bots
- 180 open-ended everyday questions (e.g. "The best street food?"). Playing several games in a row in the same channel won't repeat a question; the deck is reshuffled only after every question has been used (or when the bot restarts)
- Questions are played one at a time, up to 15 questions

## Each question

### 1. Answer (60 seconds)

The channel shows the question and an "✍️ Answer" button:

- Press "✍️ Answer" to open a window and write your answer, or type `/game herd answer <answer>`
- Answers are 1-20 characters; answers made only of symbols or spaces are rejected
- **You can change your answer until answers are grouped**: sending again replaces it
- The channel only shows "Answered N/M" and who is still answering, never other players' answers
- Answers are grouped as soon as everyone has answered; anyone who hasn't answered when 60 seconds are up sits out this question's grouping and scoring

### 2. Automatic grouping

Answers that are **written the same** go in the same group: full-width/half-width characters, upper/lower case, spaces and punctuation don't matter ("Pizza" = "pizza!"). But "fries" and "french fries" are spelled differently, so they become two groups.

Each group shows the answer as written by the first person who sent it, plus its members; bigger groups are listed first.

### 3. Host merges (30 seconds)

If there is only one group, it is scored right away. With more than one group, the host gets a menu only they can see:

- Press groups to select them (✅); with two or more selected, press "🔗 Merge". You can merge several times
- Press "✅ Done" to score right away; scoring also happens automatically after 30 seconds
- You can also type `/game herd merge 1 3` (merge groups 1 and 3) and `/game herd done`
- A merged group shows the answer of the lowest-numbered group; **merges can't be undone**

### 4. Scoring

| Situation | Result |
|---|---|
| The group that is **uniquely the biggest** and has at least 2 people | Everyone in it +1 |
| Two or more groups tie for biggest, or the biggest group has only 1 person | Nobody scores this question |
| Exactly **one** group has a single person | That person gets the 🐮 Pink Cow (taken from whoever held it) |
| No single-person group, or two or more of them | The Pink Cow stays where it is |

## End of the game

- A player who reaches **8 points** while **not holding the Pink Cow** wins; if several players do it on the same question, they share the win
- The Pink Cow holder doesn't win even at 8 points; they have to get rid of the Pink Cow first
- If nobody has won after 15 questions, the highest score among players without the Pink Cow wins (ties share the win); if that score is 0, nobody wins

At the end, everyone's score and the Pink Cow holder are announced. Games with only human players count toward stats (`/game stats`, `/game rank herd`).
