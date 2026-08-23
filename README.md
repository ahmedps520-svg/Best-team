# Squad Auction

A local, two-player football auction tracker for **one phone**. A third person (the caller)
announces players one by one in random order, the two managers bid against each other out
loud, and this app keeps score: budgets, squad slots and every fee paid.

No accounts, no server, no internet. One file.

## The rules it enforces

* Each team starts with **€100,000,000**.
* Each squad is **10 players**:

  | Position group    | Slots |
  |-------------------|-------|
  | Goalkeepers       | 2     |
  | Centre backs      | 2     |
  | Midfielders       | 2     |
  | Strikers / wingers| 2     |
  | Substitutes       | 2     |

* A team can never bid past its remaining budget, and can never fill a position group twice over —
  the app blocks it and says why.

## How to use it

1. Open `index.html` in the phone's browser (or host the repo with GitHub Pages and open the link).
   On iOS/Android use *Add to Home Screen* to get it as an app icon.
2. Tap either team name at the top to rename it.
3. The caller announces a player. Both managers bid.
4. On the **Sign player** tab, the winner types the player's name, the fee they paid (in millions,
   decimals are fine — `24.5`), taps the position and taps who signed them, then **Add to squad**.
5. Budgets, slot counts and the progress bars update on their own.
6. The **Squads** tab shows both squads slot by slot. Tap the **×** on a player to release them —
   the fee goes straight back into that team's budget.
7. **Reset** starts a fresh game: both squads emptied, €100M each. Team names are kept.

Everything is saved on the phone, so closing the browser or locking the screen mid-auction
does not lose the game.

## Files

* `index.html` — the whole app: markup, glassmorphism styling and logic in one self-contained file.
