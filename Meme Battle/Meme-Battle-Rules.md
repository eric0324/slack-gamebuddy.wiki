# Meme Battle: Rules

## Setup

- 3-8 players; add bots if you're short on people
- Everyone gets 7 caption cards (a deck of 300+ lines, e.g. "Me on Monday morning", "An engineer the day before a deploy")
- 6 rounds, one meme per round, never repeated within a game

## Each round

### 1. Caption (90 seconds)

The channel posts this round's meme with two buttons below it:

- **🃏 My hand**: shows your 7 cards (only you can see them); press one to send it. You draw a replacement automatically, so you always hold 7 cards
- **✍️ Write my own**: opens a box to type a line (1-40 characters); your hand stays the same. If the box won't open, type `/game meme write <caption>`

You can send only once per round and **can't change it after sending**. The channel message shows "Sent N/M" and who is still missing.

As soon as everyone has sent, voting starts. When the 90 seconds are up, anyone who hasn't sent gets a random card played from their hand.

### 2. Vote (60 seconds)

- All answers are shuffled and listed as A, B, C… **with no author shown, and no hint of which ones were written by hand**
- Press a letter to vote for the funniest line; **you can't vote for your own**. You can change your vote until time runs out
- As soon as all human players have voted, the results are revealed; anyone who hasn't voted after 60 seconds abstains

### 3. Results

Every line is listed from most to fewest votes with its author and vote count; hand-written lines are marked ✍️. **Each vote is +1 point**, then the current scores are shown.

## End

After 6 rounds the ranking is shown and the highest score wins; ties share the win. Games with only human players count toward stats (`/game stats`, `/game rank meme`).

## Bots

Each round a bot plays a random card from its hand and votes for a random answer that isn't its own. The voting progress only counts human players.

## Where the memes come from

- Built in: 188 popular meme templates from Imgflip (the ones that work with a single caption)
- **Channel submissions**: in each 6-round game, up to 2 rounds use memes submitted in this channel (in random positions), and those rounds credit the submitter; if there aren't enough submissions, built-in memes fill in

## Submitting memes

Anyone can submit at any time, no game needed:

- `/game meme add <image URL> [name]`: the URL must be a public `https://` image (e.g. Imgur). The bot checks that it really is an image first; image links uploaded into Slack conversations are private and won't work. Names are up to 20 characters; if you leave it out, a default name is used. On success the channel gets an announcement with the image and its number
- `/game meme list`: see this channel's submissions (number, name, submitter); only you can see it
- `/game meme remove <number>`: anyone can delete one; the channel is told who deleted which meme and who originally submitted it

Each channel has its own library, and it survives bot restarts. Memes already picked for a game in progress aren't affected by deletion. If an image stops working later, that round shows the text and URL instead and the game carries on.

Note: the replies to the meme library commands (`add`, `list`, `remove`) are currently shown in Chinese.
