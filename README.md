# ♟️ Chess111 (version 3.9)♟️

**Bobby Fischer invented Chess960 so grandmasters couldn't memorize openings. Chess111 ensures nobody can play chess at all.**

Chess111 is a browser-based chess variant where your actual Elo doesn't matter, because the game actively sabotages you until you play like a 100-rated bot. Find a brilliant tactic? Watch your `!!` badge morph into a `??` in real time as your piece teleports onto an undefended blunder square. Developed by Rey Kruger.

---

## Features

* **Real-Time Move Sabotage:** Opening Book moves are safe, but there is a chance (25%, 53%, or 100% based on gamemode) that any Good, Excellent, Great (`!`), or Brilliant (`!!`) move briefly celebrates your genius before violently transmuting into a Blunder (`??`) and teleporting your piece into danger.
* **Live Evaluation Bar & Animations:** Custom Chess.com-style SVG move badges, Web Audio sound effects, and an evaluation bar (provided by Stockfish analysis) that spikes in your favor before crashing down into oblivion.
* **Full Board Controls:** Supports click-to-move, smooth drag-and-drop, right-click square highlights, and right-click analysis arrows.
* **Shared Tilt-Loop Elo System:**
  * **Sabotage OFF (0%):** Farm easy Elo (`+15` win / `0` draw / `-12` loss) and inflate your ego.
  * **Easy (25%):** Dip your toes into survivable RNG (`+25` win / `+5` draw / `-20` loss).
  * **MAD (Shared Chaos):** Watch Stockfish's pieces vanish alongside yours (`+35` win / `+10` draw / `-30` loss).
  * **Normal (53%):** Test your hubris (`+50` win / `+15` draw / `-50` loss) and watch your rating evaporate.
  * **Hell (100%):** Pure masochism (`+150` win / `+50` draw / `-25` loss) where every non-book move self-destructs.
* **Demotable Title Ladder:** Earn custom maroon title badges starting at 1500 Elo (`FM` False Master, `CM` Cope Master, `IM` Illusion Master, `GM` Griefed Master, `SGM` Stockholm Grandmaster, `TGM` True Grandmaster, and `OGM` Omega Grandmaster). Unlike FIDE, you lose your title the second your rating drops, leaving only a faded ghost of your peak rating underneath to haunt you.
* **Past Games:** View past games, saved directly in your browser!
* **LIVE Leaderboard:** View the current GLOBAL leaderboard for Chess111, updating LIVE!

---

## How to Play

1. Go to [this link](https://reykruger.github.io/Chess111/) to play.
2. Enjoy!

---

## Built With

* HTML5 / CSS3 / Vanilla JavaScript
* [chess.js](https://github.com) for move validation and game state
* [stockfish.js](https://github.com) for Black pieces bot and eval bar analysis
* Inline Cburnett-style SVG pieces & Web Audio API sound synthesis

---

## FAQ

* Why is Stockfish Elo lower than my Elo?
  - To make it easier to play Sabotage mode! Or would you rather play Sabotage mode against a Grandmaster-level bot?
* Why did you make this?
  - I dunno man, I wanted everyone to feel the suffering and pain of 100 Elo gameplay.

---

## Disclaimer

* The PGN is not properly formatted; it is just a list of the moves you have played.
* The icons are not given based on proper engine evaluation. Moves are classified by simple rules:
  - Brilliant: checkmate, promotion, or winning a minor piece or more for free.
  - Great: a safe check, or capturing something worth more than your piece.
  - Excellent: a safe capture, castling, or developing a piece from the back rank.
  - Good: everything else.
* May not work well on mobile. You have been warned!
