# Taboo: Rules

## Getting started

- 4-12 human players; bots aren't supported
- Players are randomly split into 🔴 Red and 🔵 Blue (team sizes differ by at most 1), and a random team describes first
- The teams alternate, each sending one describer per round; **everyone describes at least once**
  - Each team gets as many rounds as the larger team has players, so someone on the smaller team describes twice
  - Example: 5 players (3 vs. 2) → 3 rounds per team, 6 rounds total

## Each round

### 1. Ready (up to 60 seconds)

- The channel announces this round's describer and the teammates who will guess, with a "▶️ Start" button
- The describer presses **▶️ Start** when ready (only the describer can press it)
- No press within 60 seconds → the round is skipped and neither team scores

### 2. Describe (90 seconds)

- The describer sees a card **only they can see**: 1 word plus 5 taboo words, for example

  > 🃏 Word: "Watermelon"
  > 🚫 Taboo: fruit, summer, red, green, seeds

- The describer **types in the channel** to describe it; teammates **type in the channel** to guess
- As soon as a card is done, the next one comes up, until the 90 seconds are up
- The deck has 760+ cards covering food, places, school, work, internet slang, landmarks, movies and TV, and more. Cards don't repeat across consecutive games in the same channel; the deck is only reshuffled after every card has been drawn (or after the bot restarts)

| What happens | How it's judged | Points |
|---|---|---|
| ✅ Correct | A teammate's message **contains** the word as a whole word (plurals with -s/-es count) | Your team +1 |
| 🚨 Foul | The describer's message **contains** the word or any taboo word as a whole word | Other team +1 |
| 🚨 Foul | The describer uses a **stand-in symbol** for letters: ×, ✕, ✖, ○, 〇, ●, *, e.g. "w*ter" | Other team +1 |
| ⏭️ Skip | The describer presses "⏭️ Skip" or types `/game taboo skip` | Other team +1 |
| ⏰ Time's up | The last card that wasn't finished | No points |

- Anything the other team or spectators type in the channel is **ignored** (even saying the answer)
- Stand-in symbols only apply to the describer
- At the end of each round, the bot announces the words guessed, fouled, and skipped, plus both teams' totals

## How automatic matching works

Before matching, messages are cleaned up, then checked word by word:

- Full-width and half-width characters are treated the same, and case doesn't matter ("WATERMELON" = "watermelon")
- Spaces, punctuation, symbols, and emoji are ignored, and apostrophes are dropped ("mother's day" = "mothers day")
- **Whole words only**: the word is matched against whole words in the message, with an optional -s or -es ending. If the word is "train", guessing "trains" counts, but "training" doesn't; if "red" is taboo, saying "covered" isn't a foul
- Multi-word answers can also be typed without spaces ("spider-man" = "spiderman")
- **Spelling only**: rhymes, sound-alikes, and translations into other languages aren't caught, but they go against the spirit of Taboo, so please play fair 🙏

## Winning

- After the last round, the team with more points wins; a tied score is a tie
- Stats: everyone on the winning team gets a win; nobody wins a tie
- Press "Play again" when the game ends

## Differences from the official rules

- Typing instead of talking; fouls are caught by the bot matching text, so the other team doesn't need a buzzer
- 90 seconds per round (the official game is about 1 minute; typing is slower)
- An extra "Ready" step: the timer starts only when the describer presses Start
- A fixed number of rounds instead of a target score
