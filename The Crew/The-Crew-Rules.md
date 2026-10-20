# 🚀 The Crew: Rules

> 🤫 **Don't discuss your hand in the channel.** Communicate only through your plays and your communication. Slack can't stop people from chatting, so a co-op game relies on everyone's honesty.

## Deck and deal

- 40 cards: 🟦 blue, 🟩 green, 🟨 yellow, 🟪 purple, 1-9 in each of the 4 colors, plus 🚀 rockets 1-4
- All cards are dealt: with 4 players everyone gets 10 (10 tricks), with 5 players 8 each (8 tricks); with 3 players one player gets 14 and the other two 13, and you play 13 tricks, so the last card of the 14-card player is never played (if that card is a task, the mission fails, so pick tasks carefully)
- Whoever holds 🚀4 is the **commander**: picks a task first and leads the first trick

## Playing tricks

- The leader may play any card; everyone else **must follow the led color if they can** (a rocket lead must be followed with a rocket). Only if you can't may you play another color or a rocket
- If any rockets were played, the highest rocket wins; otherwise the highest card of the led color wins. Other colors never win, however high
- The winner leads the next trick
- **The first 10 seconds of each trick are communication time**, and nobody can play. If you want to communicate, press "📡 Communicate" as soon as you see the table message
- You have 2 minutes per card; when time runs out, the system plays your lowest legal card for you (colored cards first)

## Tasks

- Each mission reveals a set number of task cards. Starting with the commander, players take turns in join order picking one until all are taken (players may end up with different numbers of tasks)
- The owner of a task must **win the trick** containing that card themselves; if someone else wins it, the mission fails immediately
- Once every task is done the mission succeeds right away, without playing the remaining cards; if the cards run out with tasks unfinished, the mission fails

### Order tokens

| Token | Meaning |
|---|---|
| 1-5 | Which place this task must be completed in, among all tasks |
| Ω | Must be the last of all tasks |
| > >> >>> >>>> | Order among arrow tasks: > before >>, >> before >>>, … |

Tasks completed in the same trick count as completed at the same time; it's fine as long as they can be ordered to fit the tokens. Breaking the order fails the mission immediately.

## Communication

- After tasks are assigned, each player may communicate **once** per mission, before the first card of any trick (the leader may communicate and then play)
- Reveal one card from your hand (not a rocket). It must be your **highest**, **lowest**, or **only** card of that color; the system shows which one
- The communicated card stays on the table until it's played; it isn't updated even if it stops being accurate

## Special rules

| Rule | Description |
|---|---|
| 🔇 Dead zone | You still may only communicate a highest/lowest/only card, but which one it is stays hidden |
| ⏳ Comm delay | Communication is only allowed from trick N on |
| 📴 Radio silence | No communication for the whole mission |
| 🎖️ Commander's decision | Tasks are revealed one at a time; everyone says "Want it" or "Pass", and the commander decides who gets it. Tasks must be spread evenly (nobody may have 2 or more tasks than the player with the fewest) |
| 🎯 Solo task | The tasks stay hidden; the others answer whether they could handle them all, and the commander picks one person (not themselves) to take every task |
| 🤒 Crew member down | The commander picks one crew member to be down: they take no tasks, and if they win any trick the mission fails |
| 🔁 Transfer task | With 5 players, from mission 15 on, in missions without 🎯/🎖️: before the first card of the first trick, you may hand one of your tasks to another player (not one who is down), once per mission |

## Channel campaign progress

- Each channel remembers the highest mission it has unlocked (it survives bot restarts)
- A success unlocks the next mission; a failure doesn't change progress; clearing an older mission again never moves progress back
- Buttons at the end: "🚀 Next mission" after a success, "🔁 Replay mission 40" after clearing mission 40, "🔁 Retry mission" after a failure
- The host can pick an unlocked mission with `/game crew level <n>` and reset progress with `/game crew reset`

## Missions

| # | Name | Story | Tasks | Order tokens | Special |
|---|---|---|---|---|---|
| 1 | Ignition Test | The new crew's first time in the cockpit. Let's make sure everyone can work together. | 1 | — | — |
| 2 | Leaving the Atmosphere | Engines at full power, bursting through the clouds. | 2 | — | — |
| 3 | Earth Orbit | Calibrate two sets of thrusters in order. | 2 | 1, 2 | — |
| 4 | Space Station Docking | Line up the three docking rings. | 3 | — | — |
| 5 | Supply Pod Recovery | Grab the supply pod first, then deal with everything else. | 3 | 1 | — |
| 6 | Moon Landing | The landing legs go down last. | 3 | Ω | — |
| 7 | Far Side Relay | The signal keeps cutting out on the far side of the Moon. | 3 | — | 🔇 |
| 8 | Asteroid Belt Outpost | Weaving through the debris. | 4 | — | — |
| 9 | Meteor Shower | Shields off first, then the main engine. | 4 | 1, 2 | — |
| 10 | The Lost Probe | Send just one person out of the airlock to bring the probe back. | 2 | — | 🎯 |
| 11 | Mars Weather Station | Set up the antenna first, then switch on the weather instruments. | 4 | >, >> | — |
| 12 | Dust Storm | Dust covers the antenna; the signal only comes back after a while. | 4 | — | ⏳3 |
| 13 | Phobos Samples | Dig the three sample sites in order. | 4 | 1, 2, 3 | — |
| 14 | Cryo Pod Failure | A crew member is trapped in a cryo pod. | 4 | — | 🤒 |
| 15 | Jupiter Slingshot | Use Jupiter's gravity to pick up speed. | 5 | — | — |
| 16 | Europa Ice Shelf | Drill the hole first, and lower the submersible last. | 5 | 1, Ω | — |
| 17 | Solar Flare | The flare burned out every antenna. | 4 | — | 📴 |
| 18 | Repair Duty | The commander hands out the repair jobs personally. | 5 | — | 🎖️ |
| 19 | Through Saturn's Rings | Pass through the rings one layer at a time. | 5 | >, >>, >>> | — |
| 20 | Titan Lakeshore | In the thick fog, all you can see are each other's gestures. | 5 | 1, 2 | 🔇 |
| 21 | Uranus Deflection | The magnetic field twisted the hull; six spots need fixing at once. | 6 | — | — |
| 22 | Spacewalk Repair | Only one person fits in the repair suit. | 3 | — | 🎯 |
| 23 | Neptune Storm | Close the three hatches in order. | 6 | 1, 2, 3 | — |
| 24 | Edge of Pluto | The signal lags; report back to base last. | 6 | Ω | ⏳4 |
| 25 | Lost in the Kuiper Belt | Follow the four flight paths in order. | 6 | >, >>, >>>, >>>> | — |
| 26 | Medical Quarantine | A crew member is quarantined with a fever; the first job is delivering medicine. | 5 | 1 | 🤒 |
| 27 | Stardust Cloud | The dust cloud jams communications, so the commander assigns the work. | 6 | — | 🔇, 🎖️ |
| 28 | Oort Cloud Beacons | Light up seven beacons along the way. | 7 | — | — |
| 29 | Comet Chase | Four moves in one smooth sequence. | 7 | 1, 2, 3, 4 | — |
| 30 | Signal from Planet Nine | To hear the faint signal, the whole ship shuts off its radios. | 5 | — | 📴 |
| 31 | Gravity Anomaly | Steady the ship first; only then dare to cut the engines. | 7 | 1, Ω | 🔇 |
| 32 | The Commander's Choice | Only one person can go, and the comms are unstable. | 4 | — | 🎯, 🔇 |
| 33 | Dark Matter | An invisible drag. Push forward one step at a time. | 7 | >, >>, >>> | ⏳3 |
| 34 | Stargate Outpost | The commander assigns the eight gate-opening procedures. | 8 | — | 🎖️ |
| 35 | Spacetime Rift | Signals get distorted inside the rift. | 8 | 1, 2, 3 | 🔇 |
| 36 | Going In Alone | One person enters the rift; comms take a while to connect. | 5 | 1 | 🎯, ⏳2 |
| 37 | Edge of the Black Hole | Fire the engines in sequence to escape, and retract the solar sails last. | 8 | >, >>, >>>, Ω | — |
| 38 | Planet Nine Orbit | Five orbital insertion steps, and not one can go wrong. | 8 | 1, 2, 3, 4, 5 | — |
| 39 | Landing Prep | The atmosphere jams comms; the parachute opens last. | 9 | Ω | 🔇 |
| 40 | Arrival at Planet Nine | The final landing. | 10 | 1, 2, 3, Ω | 🔇 |

⏳N means communication is allowed from trick N on. A 5-player game has only 8 tricks, so missions with 8-10 tasks require completing several tasks in one trick and are naturally harder.
