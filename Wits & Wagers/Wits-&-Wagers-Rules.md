# Wits & Wagers: Rules

## Setup

- 3-10 human players, no bots
- The question bank has 195 trivia questions with numeric answers (e.g. "How tall is Taipei 101, in meters?"), only facts that don't change over time
- Playing several games in a row in the same channel won't repeat questions; the bank is reshuffled only after every question has been used (it also reshuffles when the bot restarts)
- 7 questions per game

## Each question

### 1. Write answers (60 seconds)

The channel shows the question and its unit:

- Press "✍️ Write answer" to open a form; or type `/game wager answer <number>`
- Only plain digits are accepted, with commas and a decimal point allowed, full-width digits too (e.g. `1,200`, `3.5`); words like "one thousand", "3k" and negative numbers are not. Questions with big numbers use a bigger unit (e.g. "million km")
- You can change your answer before time runs out; sending again replaces it
- The channel only shows "Answered N/M"; nobody can see anyone else's answer
- As soon as everyone has answered, betting starts; if nobody answers, the answer is revealed and the game moves to the next question

### 2. Betting (45 seconds)

The channel shows the betting board: identical answers are merged into one slot, sorted from smallest to largest and labeled with who wrote them, plus a **🔺 All too high** slot at the front.

- Press "🎯 Bet" to open a menu only you can see. Everyone has **2 markers**; press a slot to place one. Both can go on the same slot
- Press "↩️ Reset bets" to take your markers back and bet again
- Players who didn't write an answer can still bet
- The channel only shows "Done betting N/M"; nobody can see who bet where until the reveal
- As soon as everyone has placed both markers, the answer is revealed; markers not placed when the 45 seconds run out are lost

### 3. Reveal

The answer is revealed (with its unit and a short note), then:

- **Winning slot**: the **largest** answer that doesn't go over the true answer (an exact hit counts); if every answer is too high, "🔺 All too high" wins
- Each marker on the winning slot scores **+1**
- Whoever wrote the winning answer scores **+1** more (up to +3 per question)

## End

After 7 questions the highest score wins; ties share the win. Games with only human players count toward stats (`/game stats`, `/game rank wager`).
