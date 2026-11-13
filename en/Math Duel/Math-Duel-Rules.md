# Math Duel: Rules

## Setup

- 2-8 human players, no bots
- When the host presses "Start", the channel shows the player list and a rules summary, then posts the settings panel

## Settings panel

| Setting | Options | Default |
|---|---|---|
| Mode | Compare fractions, Arithmetic | Arithmetic |
| Difficulty | Easy, Normal, Hard, Hell | Normal |
| Questions | 10, 15, 20 | 10 |

- The current choices are marked ✅, and the panel updates in place when a button is pressed
- You can also type `/game math set fractions hard 20` to change several settings at once (not case-sensitive); if any word isn't recognized, nothing changes and only the host sees the list of available settings
- Only the host can change the settings and start the questions
- The game starts when the host presses "▶️ Start" (or types `/game math go`); **after 60 seconds it starts with the current settings anyway**
- The channel then announces this game's settings (e.g. "📐 This game: Arithmetic · Normal · 10 questions") and shows question 1

## Question types

### Arithmetic

Each question is `a ○ b = ?` with a random operator: +, −, × or ÷. The answer is always a non-negative whole number: subtraction never goes negative, and division always comes out even.

| Difficulty | + and − | × | ÷ |
|---|---|---|---|
| Easy | Both numbers 1-20 | 1-9 × 1-9 | Divisor 1-9, quotient 1-9 |
| Normal | Both numbers 10-99 | 2-12 × 2-12 | Divisor 2-12, quotient 2-12 |
| Hard | Both numbers 100-999 | 12-99 × 2-9 | Divisor 2-12, quotient 10-99 |

**Hell** has no `a ○ b` questions. Instead it picks randomly from four types:

| Type | Question | Example |
|---|---|---|
| Derivative | `f(x) = a·xⁿ + b·xᵐ + c`, find `f′(k)`; a and b are 1-5, n is 2-4, m is smaller than n, c is 0-9, k is 1-3 | `f(x) = 3x⁴ + 2x² + 5, f′(2)` → 104 |
| Integral | `∫₀ᵏ (a·xⁿ + c) dx`; n is 1-3, a is 1-3 times (n+1), c is 0-9, k is 1-3 | `∫₀² (6x² + 1) dx` → 18 |
| Limit | The expanded quadratic of `(x − k)(x + b)` divided by `(x − k)`, as x→k; k and b are 1-9 | `lim(x→3) (x² + 2x − 15) / (x − 3)` → 8 |
| Mixed | `a + b × c − d ÷ e` (× and ÷ first, division comes out even), or `√(n²) + m²` (n is 2-15, m is 2-12) | `25 + 3 × 4 − 18 ÷ 6` → 34; `√49 + 5²` → 32 |

Every arithmetic question (Hell included) has **4 options**: the right answer and 3 close wrong ones (off by 1-10, or by 20, 30, 40 or 50), all non-negative whole numbers, in random order.

### Compare fractions

Each question shows two fractions `a/b ? c/d`: is the left side smaller, equal or bigger? The buttons are `<`, `=` and `>`.

| Difficulty | Fractions |
|---|---|
| Easy | Proper fractions with denominators 2-10; the two share the same denominator or the same numerator |
| Normal | Proper fractions with denominators 2-12; the two denominators differ |
| Hard | Denominators 2-20, can be improper (numerator up to twice the denominator); the two denominators differ |
| Hell | Proper fractions with denominators 11-50, less than 0.05 apart |

On Normal, Hard and Hell, about **1 in 5** questions uses equivalent fractions (e.g. `2/3 ? 4/6`), so "=" can be the right answer; Easy never has equivalent fractions. The two fractions in a question are never written exactly the same.

## Each question

### 1. Answer (10 seconds, 20 on Hell)

The channel shows the question panel: the question number (N/total), the question and the option buttons.

- Press an option button, or type `/game math answer <option>` (a number for arithmetic, `<`, `=` or `>` for fractions)
- **One answer per player per question**, and it can't be changed; trying again shows "You already answered"
- After answering, only you see "Answer received". **You won't know if you're right until the reveal**
- The panel only shows "Answered N/M", never who picked what
- The answer is revealed as soon as everyone has answered, or when time runs out with the answers received so far

### 2. Scoring

| Situation | Points |
|---|---|
| 1st correct answer | 10 + 5 = 15 |
| 2nd correct answer | 10 + 4 = 14 |
| 3rd correct answer | 10 + 3 = 13 |
| 4th correct answer | 10 + 2 = 12 |
| 5th correct answer | 10 + 1 = 11 |
| 6th correct answer or later | 10 |
| Wrong or no answer | 0 |

The speed bonus goes by order **among the correct answers**: someone answering wrong before you doesn't push you down.

### 3. Reveal

The channel announces the right answer, who got it right (in order, with their points), who got it wrong, who didn't answer, and the current scores. The next question comes 3 seconds after the reveal.

## End of the game

- After the last question, the final ranking is announced: highest total first, ties share a rank (e.g. 1, 1, 3), with how many questions each player got right
- **The highest total wins**; tied players all win. If the highest score is 0, nobody wins
- A "Play again" button appears afterwards; only players from the last game can press it, and whoever presses it hosts the new room

Games that finish normally count toward stats (`/game stats`, `/game rank math`). If the host cancels with `/game math cancel`, the channel shows the current scores, but the game doesn't count toward stats and there's no "Play again" button.
