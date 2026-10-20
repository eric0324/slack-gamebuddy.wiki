# 🎨 Dixit: Rules

Follows the original Dixit rules and scoring, with the target score changed to 20 points.

## Cards and hands

- Deck: the built-in Meme Battle memes, plus memes added to this channel (cards with the same URL count once), shuffled at the start; played cards are not shuffled back in
- Cards only show the image and a number; you can't see the meme's name or who added it
- 4-8 players: 6 cards each; 3 players: 7 cards each
- Storytellers take turns in join order; the host is the storyteller in round 1

## Each round

| Phase | Time | What happens |
|---|---|---|
| Clue | 120 sec | The storyteller presses "🃏 My hand", picks a card and enters a clue (1-50 characters) in the popup; or uses `/game dixit clue <number> <clue>`. Before sending, the last card picked counts; after sending, it can't be changed |
| Play | 90 sec | The clue is announced in the channel, and everyone else plays the card from their hand that best fits it (in a 3-player game, 2 cards each); played cards can't be taken back |
| Vote | 60 sec | All played cards are shuffled and shown with numbers 1, 2, 3…, with no way to tell who played which; each non-storyteller votes for the card they think is the storyteller's. You can't vote for your own card, and you can change your vote until time runs out |

When everyone has played or voted, the game moves on right away without waiting for the timer.

## Scoring

- **Everyone** or **nobody** finds the storyteller's card (including when nobody votes): the storyteller gets 0, everyone else +2
- Otherwise: the storyteller and everyone who found it get +3
- Also, each vote on a non-storyteller card gives the player who played it +1 (in a 3-player game, the two cards count separately); votes on the storyteller's card give no extra points

At the reveal, the channel announces which number was the storyteller's card, who played each card and who voted for it, the points this round, and the total scores.

### Example (4 players, storyteller A)

| Votes | Result |
|---|---|
| B votes for A's card, C and D vote for B's card | A +3, B +3 +2 = 5, C 0, D 0 |
| B, C and D all vote for A's card | A 0; B, C and D +2 each |
| B votes for C's card, C and D vote for B's card | A 0; B +2 +2 = 4, C +2 +1 = 3, D +2 |

## Refilling and the end

- If someone's total reaches **20 points** after the reveal, the game ends
- Otherwise everyone refills to 6 cards (7 in a 3-player game); if the deck can't refill everyone, the game ends
- The highest total wins; ties share the win

## When nobody responds

| Situation | Result |
|---|---|
| The storyteller doesn't send a clue within 120 sec (even if a card was picked) | The round is skipped, no points, hands unchanged, and the next storyteller goes |
| Someone hasn't played when the 90 sec are up | A random card from their hand is played for them (up to 2 in a 3-player game) |
| Someone hasn't voted when the 60 sec are up | Counts as abstaining (didn't find it, and gives no votes to others) |
| A full lap of storytellers in a row gives no clue | The game ends automatically and doesn't count toward stats |

The host can cancel at any time with `/game dixit cancel` (doesn't count toward stats).
