# Spyfall: Rules

## Rooms and players

For every command and button, see [[Spyfall commands|Spyfall-Commands]].

- The game needs **4-10 players**, bots included
- A channel can only run one game at a time (of any kind)

## Dealing

- When the game starts, the bot picks the spy at random and draws a location from the location list (100 locations, e.g. Night Market, Emergency Room, Space Station, Dinosaur Park)
- There is usually **1 spy**; with **7+ players** there is a 30% chance of **2 spies**, who don't know each other
- **Last game's spy won't be the spy again this game** (same channel, whether you press "Play again" or open a new room); they can be the spy again the game after
- Civilians get a DM: "Location: X, Your role: Y". Each location has 12 roles, some of them silly (e.g. the Hot Pot Restaurant's "Controversial Taro Dropper"); the role is just for flavor
- The spy gets "You're the spy and don't know the location", plus **a list of every possible location**; in games with 7+ players, the DM also says "There may be another spy this game" (whether or not there is)
- The start announcement only shows the player count and how many spies there might be (1 with fewer than 7 players, 1-2 with 7+). With 5+ players it adds "There may be special roles this game", but never says which ones are actually in play

## 🎭 Special roles

With 5+ players, each game may include the special roles below (30% chance each; both, one, or neither may show up). Special roles are on the **civilians' side**, win or lose with the civilians, and can't guess the location.

- 😵 **Confused**: gets a **fake location** and a role from that fake location. The DM looks exactly like a normal civilian's, so **they don't know it either**. If your answers don't match anyone else's, maybe you're the Confused one! Accusing the Confused player counts as accusing the wrong person, and the spy wins
- 🔎 **Informant**: gets the real location and role, plus an extra line: "the spy is either X or Y" (one of them is the spy, the other isn't). Be too obvious and the spy may come after you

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
- With 2 spies, the game ends as soon as **either** one guesses: a correct guess wins for both spies, a wrong guess loses for both
- If the spy is accused, they get **60 seconds** for one last guess; with 2 spies, only the accused one can guess
- Matching ignores case and spaces (`guess hotel` and `guess Hot el` both match "Hotel")

## Winning

- **Spy wins**: someone who isn't a spy (a civilian, the Confused player, or the Informant) is accused, nobody is accused, or the spy guesses the location
- **Civilians win**: the spy is accused and then guesses wrong or doesn't guess within 60 seconds; or the spy guesses wrong during questioning. With 2 spies, catching either one is enough
- The Confused player and the Informant win or lose with the civilians; 2 spies win or lose together
- When the game ends, the location, every spy, and every civilian's role are revealed (the Confused player is marked along with their fake location, and the Informant is marked too), and a "Play again" button appears

## 🤖 Bots

- Bots show up with names like 🤖Sam and 🤖Carmen
- On a bot's turn to ask, it immediately picks someone at random and asks a generic question (e.g. "Do you think it gets crowded here?")
- When asked, civilian bots answer with a hint line for the location (never naming it); a Confused bot answers with a hint line for its fake location; spy bots give vague answers
- Bots vote for a random player (never themselves, never abstaining); in a tiebreaker, bots finish their defense right away
- Spy bots never guess the location on their own; they only guess at random when accused
