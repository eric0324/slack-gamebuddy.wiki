# 🔗 Emoji Telephone: Rules

## Setup

- Everyone secretly gets a prompt from the prompt pool (no repeats within a game); it's the start of their own chain and is never shown in the channel
- Prompts include idioms, movies and shows, food, everyday life, and actions and jobs; within a channel prompts don't repeat across games, and the pool is reshuffled only after every prompt has been dealt
- The passing order is the join order and is announced in the channel at the start (e.g. A → B → C → D → A)

## Steps

A game passes around just once, in K steps: K = the number of players when it's even, or players - 1 when it's odd. On every step everyone answers **at the same time**, and each player holds exactly one chain.

| Step | You get | What to do | Time |
|---|---|---|---|
| 🎨 Odd steps | Text (the starting prompt or the previous guess) | Describe it using only emoji | 90 sec |
| 🧠 Even steps | The previous player's emoji (no text visible) | Guess in words what it is | 60 sec |

- On step 1 each chain's owner acts out their own prompt in emoji; after that every step goes to the next player in the passing order
- A chain never comes back to the same person; the last step is always a text guess
- Pressing "✍️ Answer" shows only you what you got and opens the answer window; you can also type `/game emoji send <answer>`
- You can resubmit to overwrite your answer before time runs out; once everyone who needs to answer has submitted, the game moves to the next step early
- The channel only shows "Submitted N/M"; no prompts or entries appear before the reveal

## Emoji rules

- Emoji only: paste Unicode emoji or type Slack `:shortcode:`s (e.g. `:bubble_tea:`, `:wave::skin-tone-3:`); you can mix both and use spaces
- 1-20 emoji; a ZWJ sequence (e.g. 👨‍👩‍👧), a flag, a keycap (e.g. 1️⃣) or a shortcode each count as 1
- No regular text mixed in (letters of any language), no standalone numbers or symbols, punctuation, `<3`, or non-ASCII shortcodes
- The bot doesn't check whether a shortcode exists in your workspace, so please don't sneak words in with fake shortcodes

Guesses: 1-30 characters, no other limits.

## Missed and skipped turns

- If you don't submit before time runs out, that step is marked "didn't submit" on that chain and the game carries on
- The next player gets the most recent entry of the type they need: emoji steps get the latest text, guess steps get the latest emoji
- If a chain has no emoji yet at a guess step (every emoji before it was missed), that player sits the step out and isn't counted in "Submitted"
- If nobody who needed to answer submits anything for a whole step, everyone is assumed to be away and the game is stopped (no stats recorded)

## Revealing the chains

After the last step, the channel posts every chain in order: the owner, the starting prompt, then each entry's number (`chain-step`, e.g. `2-3`), type, author and content. Missed steps show "⌛ someone didn't submit" with no number; steps someone sat out aren't shown.

## Voting

- Everyone casts 1 vote for "🎨 Best emoji" and 1 vote for "🧠 Best guess" using the buttons on the channel voting message, picking from a number menu only they can see
- You can't vote for your own entries (they aren't listed); you can change your vote before time runs out
- If a category has nothing you can vote for, it counts as voted
- Results are revealed early once everyone has voted; after 90 seconds any missing votes are dropped
- Who voted for whom is never shown, only vote counts

## Scoring and winning

- Each vote an entry gets is +1 point for its author (both categories combined)
- The reveal shows the best emoji and best guess (the top entries in each category, all tied entries listed; none if nobody got votes) and the score ranking
- The highest score wins; ties share the win (including everyone at 0)
