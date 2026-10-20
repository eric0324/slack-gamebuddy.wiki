# The Chameleon: Rules

## Getting started

- 3-8 human players; bots aren't supported
- The system draws a random topic card (e.g. "Fruit") and posts its 16 words in a 4×4 grid in the channel:

| | 1 | 2 | 3 | 4 |
|---|---|---|---|---|
| **A** | Apple | Banana | Mango | Watermelon |
| **B** | Pineapple | Grape | Strawberry | Guava |
| **C** | Lychee | Longan | Kiwi | Papaya |
| **D** | Orange | Lemon | Cherry | Grapefruit |

- The system rolls to pick one cell as the **secret word**, picks a random 🦎 chameleon, and tells everyone by DM:

| Role | Players | Knows the secret word? | Goal |
|---|---|---|---|
| 🦎 Chameleon | 1 | ❌ | Blend in using the words others say, and don't get caught |
| 🙂 Civilian | Everyone else | ✅ (the DM shows the coordinate and word, e.g. `B2 "Grape"`) | Prove you know the word without letting the chameleon guess it |

## 1. Say a word (2 minutes each)

- A random player starts, then players go in join order, once each; the opening announcement lists the order
- On your turn, press **✍️ Say a word** and enter a word related to the secret word (1-20 characters) in the pop-up; or type `/game chameleon say <word>`
- The channel announces it, e.g. "🗣️ Alex: purple"
- **You can't say any of the 16 words on the topic card** (case doesn't matter; this applies to everyone, including the chameleon)
- The chameleon has to say a word too: without knowing the secret word, they can only go off what earlier players said
- No word within 2 minutes and you're skipped, recorded as "(no word)"; the host can skip an idle player with `/game chameleon next`

## 2. Discuss (2 minutes)

- Once everyone has spoken, the channel lists everyone's words
- Discuss freely in the channel who the chameleon is: whose word was especially vague? Who seemed to just follow the people before them?
- The host can press "🗳️ Start vote" or type `/game chameleon vote` to start the vote early

## 3. Vote (2 minutes)

- One vote each, and you can't vote for yourself
- You can change your vote, and only you can see who you voted for during the vote; it ends early once everyone has voted
- The player with the most votes is accused; **on a tie, the starting player's vote decides**: if they voted for one of the tied players, that player is accused, otherwise no one is accused

## 4. The chameleon guesses the secret word (2 minutes)

- If the accused player is the chameleon, the channel posts buttons for all 16 words and the chameleon presses one; or type `/game chameleon guess <word or coordinate>` (e.g. `B2`)
- Only one guess, and no guess within 2 minutes counts as wrong

## Winning

- The accused player isn't the chameleon, or no one is accused → 🦎 the chameleon escapes and wins
- The chameleon is caught but guesses the secret word → 🦎 the chameleon escapes and wins
- The chameleon is caught and guesses wrong or doesn't guess → 🙂 the civilians win

When the game ends, the secret word, the chameleon, everyone's words, and the votes are revealed. Press "Play again" to open a new room right away.

## Differences from the official rules

- One game decides the winner; no running score (the official game plays to 5 points)
- The secret word is drawn straight from the 16 cells (the official game uses two dice and a code card)
- You can't say a word on the topic card (not explicitly stated in the official rules)
