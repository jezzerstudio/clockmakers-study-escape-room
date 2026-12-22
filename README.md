# The Clockmaker's Study — a one-room escape game

[![make.fun · best-escape-room-game-20261221-1600](https://make.fun/badge/best-escape-room-game-20261221-1600.svg)](https://make.fun/bounty/best-escape-room-game-20261221-1600?utm_source=github&utm_medium=readme&utm_campaign=best-escape-room-game-20261221-1600) [![rank](https://make.fun/badge/best-escape-room-game-20261221-1600/jezzerstudio/clockmakers-study-escape-room/rank.svg)](https://make.fun/bounty/best-escape-room-game-20261221-1600/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-escape-room-game-20261221-1600) [![reward](https://make.fun/badge/best-escape-room-game-20261221-1600/jezzerstudio/clockmakers-study-escape-room/reward.svg)](https://make.fun/bounty/best-escape-room-game-20261221-1600?utm_source=github&utm_medium=readme&utm_campaign=best-escape-room-game-20261221-1600)

Entry for the make.fun bounty **"Make the best escape room game"**
(https://make.fun/bounty/best-escape-room-game-20261221-1600).

You wake in old Tomas the clockmaker's study. The door is padlocked and
card-locked, the wall clock has stopped at 11:47, and somewhere in this single
moonlit room are three locks between you and the night air.

## Play

Open `game/index.html` in a desktop browser and click **Begin escaping**.
One self-contained HTML file — no dependencies, no network requests, plays
offline. Click objects to examine them and pick up what you find; select an
inventory item, then click where to use it. The 📓 Clues journal holds every
hint — each solution is written somewhere in the room.

## What's in the room

- One room in a single frame: barred moonlit window, stopped wall clock,
  portrait with four screws, locked desk drawer, bookshelf with four coloured
  spines, exit door with padlock and card reader.
- **Three locks:** the desk drawer, a wall safe with a four-digit keypad
  behind the portrait, and the exit door (brass key + keycard).
- **Clues hidden in plain sight:** the clock stopped at 11:47; the festival
  flags in the painting (red, amber, green, blue) give the book order.
- Five-slot inventory, clue journal, timer, lock counter, original WebAudio
  sound effects, win screen with your escape time.

## Repository layout

- `main.ts` — Node.js 22.18+ entrypoint; copies `game/` + `screenshots/` to
  `/output` and writes `dossier.json` with the kit's `buildDossier`
  (locally: `mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts`).
- `game/index.html` — the playable game (inline CSS/SVG/JavaScript).
- `screenshots/` — 4 real renders of the game (JPEG, 1280×936).
- `vendor/makefun-game.ts` — make.fun kit library, copied from the bounty
  kit's `starter/vendor/makefun-game.ts` unchanged (sha256
  `dc67187521b24025ff952f8c231485a6eb92d6d71d29edd2a08154ffb4376129`).
- `transcripts/` — AI coding-agent session record for this entry.
- `LICENSE` — MIT.

Verified end-to-end in headless Chromium with an automated playthrough:
every puzzle solvable in sequence, wrong keypad code and wrong book order
rejected, no JS errors.
