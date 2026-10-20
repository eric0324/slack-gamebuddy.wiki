# 🏛️ Citadels: Commands

## Slash commands

| Command | Who | Description |
|---|---|---|
| `/game citadels new` | Anyone | Open a room (one game per channel at a time) |
| `/game citadels addbot [count]` | Host (before start) | Add bots, 1 if no count is given; up to 7 players |
| `/game citadels removebot [count]` | Host (before start) | Remove bots, starting with the last one added |
| `/game citadels start` | Host | Start the game, needs 4-7 players |
| `/game citadels cancel` | Host | Cancel the game and announce each player's current total district cost (no stats recorded) |
| `/game citadels help` | Anyone | Command help |

There are no typed commands during the game; everything uses buttons.

## Buttons

| Button | Where | Description |
|---|---|---|
| Join / Leave / Start | Room announcement | Same as other games; if the host leaves before starting, the room is cancelled |
| 🎭 Pick character | Draft message | On your turn, privately lists the characters you can still pick and this round's face-up discards |
| 🏰 Action | Board message | When your character is called, privately lists what you can do now: 💰 Take 2 gold / 🃏 Draw cards → character ability, 🔨 Build, 💰 Collect taxes, 🧪 Laboratory, ⚒️ Smithy, ✅ End turn |
| 📜 My status | Board message | Privately check your hand (purple cards include their effects), gold, this round's character and your city anytime |
| Pay 1 gold / No thanks | DM | Asked of the Graveyard owner when the Warlord destroys a district |
| Play again | At game end | Only players from the last game can press it; whoever presses it becomes the new host |

Character ability buttons: 🗡️ Assassinate, 🦹 Steal, 🔄 Swap hands, ♻️ Discard and redraw (select the cards to discard first, then press "Confirm: redraw"), 💥 Destroy. If a menu has expired (from an earlier turn, or for an action you've already taken), you'll be asked to press "🏰 Action" again.

## Timers

| Phase | Time | On timeout |
|---|---|---|
| Character draft | 45 seconds each | A random remaining character is picked |
| Character turn | 90 seconds | Takes 2 gold if you haven't gathered, keeps the first card if you're choosing drawn cards, collects taxes automatically, builds nothing, and ends the turn |
| Graveyard prompt | 20 seconds | The card isn't taken back (the Warlord's turn is paused and gets a fresh 90 seconds afterwards) |
