# Criminal Dance: Rules

## Cards

The full deck has 32 cards:

| Card | Count | Effect |
|---|---|---|
| 🔎 First Discoverer | 1 | Played automatically at the start; whoever holds it goes first |
| 🔪 Culprit | 1 | Can only be played when it's your **last card**; playing it means you got away |
| 🕵️ Detective | 4 | Playable from round 2; name a player: if they hold the Culprit and no Alibi, they're caught |
| 🛡️ Alibi | 5 | While it's in your hand, a Detective naming you doesn't catch you; no effect when played |
| 🤝 Accomplice | 2 | Play it to join the Culprit's side (announced in the channel) |
| 👀 Witness | 3 | Look at one player's whole hand |
| 🔄 Information Exchange | 3 | Everyone with cards picks one and passes it to the next player |
| 💱 Trade | 5 | You and another player each pick a card to swap |
| 🗣️ Rumor | 4 | Everyone with cards draws one at random from the previous player |
| 🧍 Bystander | 2 | No effect |
| 👦 Boy | 1 | Privately learn who currently holds the Culprit |
| 🐕 Dog | 1 | Draw a card blind from a player: if it's the Culprit, they're caught; otherwise the Dog goes into their hand |

## Setup

The deck is built for the player count: 4 cards each, all dealt. The cards below are always included, and the rest is filled randomly from the remaining cards:

| Players | Always included | Deck size |
|---|---|---|
| 3 | First Discoverer, Culprit, 1 Detective, 1 Alibi | 12 |
| 4 | + 1 Accomplice | 16 |
| 5 | First Discoverer, Culprit, 1 Detective, 2 Alibis, 1 Accomplice | 20 |
| 6 | First Discoverer, Culprit, 2 Detectives, 2 Alibis, 2 Accomplices | 24 |
| 7 | First Discoverer, Culprit, 2 Detectives, 3 Alibis, 2 Accomplices | 28 |
| 8 | All 32 cards | 32 |

Seating order is the order players joined the room. At the start, the First Discoverer is played automatically for whoever holds it. That is round 1, and the next player takes their turn.

## Your turn (60 seconds)

The channel shows the table message: the round, whose turn it is, how many cards each player has left, the cards each player has played, and who has played an Accomplice.

- Press "🃏 My hand" to see your hand (only you can see it). Each playable card has a button; cards you can't play show the reason
- Detective, Witness, Trade and Dog then ask for a target (only other players who still have cards). If there is no valid target, the card is played with no effect
- In round 1, if you only have Detectives and the Culprit left, you may play a Detective early so you don't get stuck
- If you don't play within 60 seconds, a random playable card is played for you with a random target
- Players with no cards left are skipped

### Choosing in private

Information Exchange and Trade make you pick a card to give away, and the Dog makes you pick which card to draw blind. Only you can see these menus; the channel announces who it's waiting for (without revealing the choice).

- As soon as everyone has picked, it resolves; you can't change your pick
- If you don't pick within 60 seconds, a random pick is made
- After it resolves, everyone whose hand changed privately sees what they got; the channel doesn't reveal what was passed (except the card the Dog drew)

## Winning

One game is one round; it ends as soon as someone wins:

| How it ends | Who wins |
|---|---|
| 🔪 The Culprit is played as the last card (got away) | The player who played the Culprit + everyone who played an Accomplice |
| 🕵️ A Detective catches the Culprit | **Only the player who played the Detective** |
| 🐕 The Dog draws the Culprit | **Only the player who played the Dog** |

- When a Detective names the wrong player, the channel only announces "is not the culprit" without saying why (they might not have the Culprit, or they might have an Alibi)
- The Dog ignores Alibis
- If the player who played the Detective or the Dog had played an Accomplice, the Accomplice comes first: they don't win, and nobody wins this game

At the end, the bot announces the winners, how the game ended, who the Culprit and Accomplices were, and everyone's final hand. Games with only human players count toward stats (`/game stats`, `/game rank criminal`).

## Bots

- If a bot knows who holds the Culprit, it plays a Detective on them first (it forgets once cards move)
- It doesn't play Alibis on purpose
- While holding the Culprit, it gives away other cards in Information Exchange and Trade
- Which card the Dog draws is random
