# 💎 Incan Gold: Rules

Follows the official Incan Gold rules.

## Cards

- **30 expedition cards**
  - 💎 15 treasure cards: 1, 2, 3, 4, 5, 5, 7, 7, 9, 11, 11, 13, 14, 15, 17 gems
  - 5 kinds of hazards, 3 of each: 🕷️ Spiders, 🐍 Snakes, 🔥 Fire, 🪨 Rockslide, 🧟 Mummy
- **5 🏺 Artifacts**: not in the deck at the start. One is added and the deck is shuffled at the start of each temple; artifacts that aren't revealed stay in the deck and can still turn up in later temples

## How a temple plays

A game has 5 temples. At the start of each temple everyone is in the cave, then each step reveals 1 card:

| Revealed | Result |
|---|---|
| 💎 Treasure | Split evenly among players in the cave (rounded down); the remainder stays on the path |
| 🏺 Artifact | Placed on the path |
| Hazard (first of its kind) | Nothing happens |
| Hazard (second of the same kind) | **The expedition fails**: everyone in the cave loses the gems they got in this temple, and that hazard card is removed from the game |

If the expedition didn't fail, everyone in the cave **secretly and simultaneously** chooses "🔦 Continue" or "⛺ Return to camp":

- Only you can see what you chose, and you can change it before the reveal; the channel only shows "Chosen N/M"
- As soon as everyone has chosen, the choices are revealed; **anyone who hasn't chosen after 30 seconds returns to camp** (marked "timed out" in the reveal)
- Bots choose immediately

## Returning to camp

- Players returning to camp split the gems left on the path (the remainder stays on the path) and store them in their tent together with the gems they got in this temple; gems in your tent can't be lost
- When **exactly one** player returns to camp, they take every artifact on the path; if two or more return at the same time, nobody gets them
- Artifact points depend on the order they're brought back to camp across the whole game: the 1st-3rd are worth 5 points each, the 4th and 5th 10 points each

## End of a temple

- A temple ends when everyone has returned to camp or the expedition fails
- Artifacts left on the path are removed from the game; the other revealed cards are shuffled back into the deck
- Tents are secret: at the end of each temple only you see "Your tent: X gem(s), Y artifact(s), Z points total"

## Winning

After 5 temples, the player with the highest total of tent gems + artifact points wins; ties go to whoever has more artifacts; if still tied, they share the win.

## Bot strategy

Hazard risk = (cards left in the deck of hazard kinds already seen in this temple) ÷ (cards in the deck). Bots check in order:

1. Alone in the cave and there's an artifact on the path → return to camp
2. Hazard risk ≥ 0.2 → return to camp
3. Got 10 or more gems in this temple and hazard risk is above 0 → return to camp
4. Otherwise → continue
