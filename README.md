# Edge·21 — Blackjack Play Guide & Discipline Tracker

A single-file, offline-friendly web app that helps online blackjack players make correct decisions and — more importantly — **play with discipline so they don't lose their whole bankroll.**

**Live app:** https://kennetbsb.github.io/edge21-blackjack/

> Educational tool for strategy practice and bankroll discipline. It does not place bets or connect to any casino. Gamble responsibly.

## What it does

- **Two games:** Infinite Blackjack (8 decks, S17, no surrender, no double-after-split, **no re-splitting**, 6-Card Charlie, 50% cut card) and Standard Blackjack (configurable decks, S17/H17, surrender, DAS, re-splits).
- **Best-move advisor:** correct play for every hand — Hit / Stand / Double / Split / Surrender / Blackjack — for your two cards vs the dealer's up card, plus multi-card hands and per-hand split advice.
- **Basic vs Advanced strategy:** switch between pure basic strategy and card-counting **deviations (the Illustrious 18)** plus the insurance deviation.
- **Card counting:** Hi-Lo, KO, and Omega II. Running count, **true count to one decimal** (with a "neutral" flag so mild drift doesn't read as a signal), decks remaining, penetration, and a Hi-Lo "decision count" that drives the advice.
- **Bet sizing you can act on:** every round tells you how many units to bet, why, and **what true count triggers the next raise** — ramped by the count and hard-capped at ⅕ of your bankroll.
- **Insurance prompt the moment the dealer shows an Ace** — before you act, as the table asks it — with a TAKE/DECLINE call based on the count.
- **Side-bet guidance:** each side bet is labelled BET / thin +EV / skip with a suggested stake, plus an alert when one actually turns profitable.
- **6-Card Charlie & insurance/surrender logging** with the correct payouts.
- **Round-by-round tracking:** log your hand, the dealer's hand, and other players' cards; every card auto-counts. Review any past round.
- **Bankroll discipline (the point of the app):**
  - Set a **hard loss limit** and a **walk-away win target**.
  - Hit the loss limit and the screen glows red with a stop-and-breathe warning.
  - Hit the target and it glows green with confetti and a nudge to walk away while ahead.
  - Live bankroll graph, session P/L, win/loss record, and an end-of-session report.
- **Currency aware:** pick your country/currency and unit value (e.g. 1 unit = ₹50); P/L shown in real money.
- **Casino theme** in light and dark, with tactile chips, card/chip sound effects, and a volume control.
- **Everything auto-saves** in your browser and persists across shoes and refreshes.

## The honest caveat about counting

In **Infinite Blackjack the count is real but capped by the 50% cut card**, so the betting edge is small — the app says so and keeps bet advice modest. Most online RNG blackjack reshuffles every hand, which removes the count entirely; there the app is a **basic-strategy and discipline trainer**, which is still the most valuable thing for a recreational player.

## Run it

It's one static HTML file — no build, no server, no dependencies.

- Open `index.html` in any modern browser, **or**
- Visit the live link above.

## Tech

Vanilla HTML/CSS/JavaScript in a single file. Card-counting Monte-Carlo for side-bet odds, Canvas for the bankroll graph and confetti, and the Web Audio API for synthesized sound effects (no audio files). Respects `prefers-reduced-motion`.

## License

MIT — see [LICENSE](LICENSE).
