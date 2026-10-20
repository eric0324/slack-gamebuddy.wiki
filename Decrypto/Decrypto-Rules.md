# Decrypto: Rules

## Getting started

- 4-12 human players; bots aren't supported
- Players are randomly split into **⚫ Black** and **⚪ White** (team sizes differ by at most 1)
- Each team draws **4 secret words**, numbered 1-4, sent by DM to its own members; the other team can't see them

## Each round (both teams at the same time)

### 1. Write clues (3 minutes)

- Each team has one **encryptor** (rotating every round), who gets a **3-digit code** by DM: 3 different numbers from 1-4, e.g. `4-1-3`
- The encryptor presses "✍️ Write clues" and, in the pop-up, writes one clue **in code order** for each number, so teammates can link it to the word with that number
  - For example, if the words are 1 Train, 3 Clock, 4 Ocean and the code is 4-1-3 → clues "wave → platform → tick"
- If a team hasn't written clues when time runs out, its clues are blank

### 2. Vote (3 minutes)

Once both teams' clues are revealed, everyone votes on their own with buttons (you can change your pick, and only you can see what you picked):

| Button | Who can vote | What to vote on |
|---|---|---|
| 🔓 Decode our code | Everyone on your team except the encryptor | Your team's code this round |
| 🕵️ Intercept their code | Everyone on both teams (encryptors included), **from round 2** | The other team's code this round |

- Each team's answer is decided by majority; on a tie, one of the top picks is chosen at random
- The reveal comes early once everyone has voted

### 3. Reveal

- Your team's decode answer is wrong → you get 1 **❌ Wrong**
- Your intercept answer matches the other team's code → you get 1 **🕵️ Intercept**
- No decode votes counts as wrong; no intercept votes counts as no intercept

## Clue history

Press "📜 Clue history" to see every clue each team has used under each number (anyone can press it, and only you see the result). This is what intercepting is all about: if the other team's word 1 has shown up as "platform" and "ticket" in earlier rounds, and this round you see "tracks", it's probably 1.

So the encryptor has to strike a balance: clues that are too direct are easy to intercept; clues that are too obscure make teammates decode wrong.

## Winning

- A team with **2** successful intercepts → that team wins
- A team with **2** wrong decodes → that team loses
- If both teams hit a condition at the same time, or after **round 8** → compare (intercepts − wrong decodes); higher wins, a tie is a tie

When the game ends, both teams' secret words are revealed.
