# Spyfall: Rules

## Rooms and players

For every command and button, see [[Spyfall commands|Spyfall-Commands]].

- The game needs **4-10 players**, bots included
- A channel can only run one game at a time (of any kind)

## Dealing

- When the game starts, the bot picks **1 spy** at random and draws a location from the location list (30+ locations, e.g. Night Market, Emergency Room, Space Station)
- Civilians get a DM: "Location: X, Your role: Y". The role is just for flavor, and roles may repeat with more players
- The spy gets "You're the spy and don't know the location", plus **a list of every possible location**

## Questions (8 minutes)

1. A random player asks first and sees a "pick who to ask" set of buttons in the channel; they have **40 seconds** to choose, or someone is picked at random
2. Once chosen, the channel announces "🎤 A asks B", and A and B type their question and answer right in the channel. B has **40 seconds** to answer and presses "Done answering" when finished
3. Then B asks someone, but B **can't ask A, who just asked them**
4. The remaining time is announced when questioning starts and when 1 minute is left; after 8 minutes, the vote begins

Tip: civilians shouldn't be too obvious with questions and answers, or the spy will guess the location; but being too vague makes you look like the spy.

## Voting and tiebreakers

- Everyone votes together, **60 seconds**; you can change your vote, not voting counts as abstaining, the vote ends as soon as everyone has voted, and everyone's votes are revealed
- The player with the most votes is **accused**
- If the top vote is tied, there's a **tiebreaker**: the tied players each defend themselves for **40 seconds**, in join order, then everyone votes again but only for the tied players or to abstain, and **the tied players can't vote**
- If the tiebreaker is still tied, or everyone abstains, **the spy got away**

## 🕵️ The spy guesses the location

- During questioning, the spy can type `/game spyfall guess <location>` **at any time** to guess once; a correct guess wins for the spy, a wrong guess wins for the civilians, and the game ends right away
- If the spy is accused, they get **60 seconds** for one last guess
- Matching ignores case and spaces (`guess hotel` and `guess Hot el` both match "Hotel")

## Winning

- **Spy wins**: a civilian is accused, nobody is accused, or the spy guesses the location
- **Civilians win**: the spy is accused and then guesses wrong or doesn't guess within 60 seconds; or the spy guesses wrong during questioning
- When the game ends, the location, the spy, and every civilian's role are revealed, and a "Play again" button appears

## 🤖 Bots

- Bots show up with names like 🤖Sam and 🤖Carmen
- On a bot's turn to ask, it immediately picks someone at random and asks a generic question (e.g. "Do you think it gets crowded here?")
- When asked, civilian bots answer with a hint line for the location (never naming it); spy bots give vague answers
- Bots vote for a random player (never themselves, never abstaining); in a tiebreaker, bots finish their defense right away
- Spy bots never guess the location on their own; they only guess at random when accused
