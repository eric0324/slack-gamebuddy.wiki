# 🔎 Deception: Rules

Follows the original Deception: Murder in Hong Kong rules, without the event tile variant. Differences from the physical game are listed at the end.

## Roles

First, 1 Forensic Scientist is picked at random from all players (revealed publicly); everyone else gets a random role:

| Players | Forensic Scientist | Murderer | Accomplice | Witness | Investigator |
|---|---|---|---|---|---|
| 4 | 1 | 1 | 0 | 0 | 2 |
| 5 | 1 | 1 | 0 | 0 | 3 |
| 6-12 | 1 | 1 | 1 | 1 | players − 4 |

| Role | Team | Knows |
|---|---|---|
| 🔬 Forensic Scientist | Good | The Murderer, the Accomplice and the solution; can only hint with bullets, can't reveal the solution in the channel, doesn't speak and can't solve |
| Investigator | Good | Only their own role |
| Witness | Good | Which two players are the Murderer and the Accomplice, but not which is which, and not the solution |
| Murderer | Murderer | The solution they picked |
| Accomplice | Murderer | Who the Murderer is and the solution |

Roles are sent by DM, and you can press "🗂️ My role" anytime to see yours again. Seat order is the order players joined the room.

## Cards

- Everyone except the Forensic Scientist gets **4 Means cards** (weapons or methods) and **4 Clue cards** (items or traces left at the scene), all shown publicly in the channel under "On the table"
- There are 120 Means and 144 Clues; English games use an English translation of the same word lists, with the same counts. No word repeats within a game
- Everyone except the Forensic Scientist has 1 **badge**, which is their only chance to solve in the whole game (the Murderer and Accomplice have one too)

## Night

1. The channel announces that night falls, and the Murderer gets a DM: first pick 1 of their 4 Means, then 1 of their 4 Clues; once picked, it can't be changed
2. At daybreak: the Forensic Scientist privately learns the Murderer, the Accomplice and the solution; the Accomplice learns the Murderer and the solution; the Witness learns which two players are the Murderer and the Accomplice (in random order); Investigators learn nothing new

Night lasts 90 seconds; anything the Murderer hasn't picked is chosen at random from their cards, and the timeout isn't announced in the channel.

## Tiles

Each tile has a topic and 6 options, and holds at most 1 bullet:

- **Cause of Death tile**: 1, always used (Suffocation, Blunt Force, Blood Loss, Poisoning, Sudden Illness, Accident)
- **Location tiles**: pick 1 of 4 (Home, Public Place, Outdoors, Work & Transit)
- **Scene tiles**: 22 shuffled into a stack, such as Time of Crime, Weather, Murderer's Personality, Motive, Evidence Material…

## Flow

3 rounds, each with an "Evidence" phase followed by a "Presentation" phase.

### Round 1 evidence

The Forensic Scientist places 1 bullet on each of the 6 tiles (Cause of Death, the chosen location tile, and the 4 drawn scene tiles) in whatever order they like. Pick a tile first, then an option; choosing "Location (pick 1 of 4)" lists all 4 location tiles at once, and pressing an option decides both which location tile is used and where the bullet goes. Bullets can't be moved once placed, and the order they're placed in can itself be a hint. Everyone may discuss freely in the channel during the evidence phase.

### Round 2 and 3 evidence

The system draws 1 new scene tile, and the Forensic Scientist picks one old **scene tile** to replace (the Cause of Death and location tiles can't be replaced), then places a bullet on the new tile. The old tile is removed along with its bullet.

### Presentation

Everyone except the Forensic Scientist (including those who used their badge) speaks once, in seat order starting after the Forensic Scientist. On your turn, the channel shows "@you's turn to speak (90s)"; type in the channel and press "✅ Done" when finished. The system neither reads nor blocks channel messages, and others can talk too; taking turns is just a prompt and a timer.

Example: seats A, B, C, D, E with C as the Forensic Scientist → speaking order D, E, A, B.

## Solving

From the end of the night until the last speaker of round 3 finishes, anyone with a badge can press "🔍 Solve" at any time (during evidence or presentation; the game doesn't pause):

1. Pick a suspect (anyone except the Forensic Scientist and yourself)
2. Pick 1 of the suspect's Means
3. Pick 1 of the suspect's Clues; pressing it submits

The guess is shown publicly in the channel and the system judges it automatically:

- **Wrong**: only "Wrong." is announced, without saying which part was wrong; the badge is used up, and the player keeps speaking as usual
- **Correct**: the case is solved and the good team wins; in games with a Witness, the turnaround follows

## Turnaround

When the case is solved in a game with a Witness, the channel reveals the Murderer, but the Murderer gets one last chance: the system DMs the Murderer to name one player other than the Forensic Scientist, the Murderer and the Accomplice, and the Accomplice gets a DM saying the Murderer is trying to name the Witness.

- Names the Witness → the Murderer's team wins
- Names someone else, or doesn't name anyone within 120 seconds → the good team wins

## Timers

| Phase | Seconds | On timeout |
|---|---|---|
| Night | 90 | Anything the Murderer hasn't picked is chosen at random (not announced) |
| Round 1 evidence | 240 | Tiles without a bullet give no hint; **if no bullet was placed at all, the game is stopped** |
| Round 2 and 3 evidence | 120 | No tile is replaced this round |
| Each speaker | 90 | Moves to the next speaker |
| Turnaround | 120 | Counts as not naming the Witness; the good team wins |

The system never places bullets at random for the Forensic Scientist, because a wrong hint is worse than no hint. If the Forensic Scientist places no bullets at all in round 1, the channel announces that the Forensic Scientist did not respond and the game is stopped, along with the solution; the game isn't recorded and there's no "Play again".

## Winning

| Outcome | Winners |
|---|---|
| Someone solves the case (no Witness, or the turnaround misses the Witness) | Forensic Scientist, Investigators, Witness |
| The turnaround names the Witness | Murderer, Accomplice |
| Nobody has solved it when the last speaker of round 3 finishes | Murderer, Accomplice |
| All Investigators and the Witness have used their badges | Murderer, Accomplice (ends immediately) |

At the end, everyone's role, the solution and the result of every solve attempt are revealed.

## Differences from the physical game

- **The Accomplice and Witness are always included with 6 or more players** (optional in the original); with 4-5 players they're left out, as in the original
- The Forensic Scientist is picked at random
- **If the Forensic Scientist places no bullet in round 1, the game is stopped** and not recorded; in rounds 2 and 3, a timeout means no tile is replaced
- Solve attempts are judged by the system (in the original, the Forensic Scientist answers "wrong")
- 90 seconds to speak (about 30 in the original; typing is slower than talking); Slack can't stop people from cutting in, so taking turns is only a prompt
- Only the Murderer presses the turnaround button (in the original, the Murderer and Accomplice discuss it); the Accomplice can DM the Murderer to discuss. No pick within 120 seconds counts as a miss
- When all Investigators and the Witness have used their badges, the Murderer's team wins immediately
- No bots
