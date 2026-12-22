# AI session record — summary (honest label)

This file is a **summary of the build process**, written after the fact from
the build notes. It is NOT a raw harness session log, and it does not pretend
to be one. If the submission form accepts loose transcript files, this summary
can accompany the entry; a raw session bundle from the agent harness would be
stronger evidence and should replace or supplement it if available.

## What was asked

On 22 Dec 2026 the entrant (Jezzer, Jezzer Studio) asked his AI agent
(Reiyji, Muse Spark) to build a complete escape room game for the make.fun
bounty "Make the best escape room game" ($100 USDC, 50 places paid, deadline
22 Dec 2026 23:00 WIB / 16:00 UTC) and to handle everything that could be
handled for him. He had registered on make.fun with his Phantom wallet.

Brief requirements taken from the bounty page: complete original escape room,
plays offline in a desktop browser from static files, no network requests,
one room in a single frame, two or three locks, a clue hidden in plain sight,
a keypad or dial, an inventory; deliverables a public GitHub repo (or source
bundle) under an OSI-approved license with main.ts (Node 22) at the root,
vendor/makefun-game.ts from the kit unchanged, game/ static files, 3–4 real
screenshots, and the AI transcripts.

## What the agent built

"The Clockmaker's Study": a single self-contained HTML file
(game/index.html, ~40 KB, inline CSS/SVG/JavaScript, zero dependencies, zero
network requests). One moonlit study in a single frame: barred window, wall
clock stopped at 11:47, portrait, desk, bookshelf, rug, exit door with
padlock and card reader.

Three chained locks:
1. Small key under the rug corner opens the desk drawer (screwdriver + note).
2. Screwdriver removes the portrait (four screws), revealing a wall safe;
   the stopped clock gives the keypad code 1147; the safe holds the brass key.
3. Coloured books pulled in the order of the festival flags in the painting
   (red, amber, green, blue) open a secret compartment with the blue keycard.
   The door needs the brass key, then the keycard.

Plus: five-slot inventory (select item, click target), clue journal, timer,
lock counter, original WebAudio sound effects, win screen with escape time.

## Verification performed

Automated playthrough in headless Chromium (DOM clicks in walkthrough order,
including negative tests: wrong keypad code and wrong book order): all
puzzles solvable in sequence, win overlay shown, lock counter 3/3, zero JS
errors. Four screenshots rendered from the real game (room, keypad, secret
compartment, escaped) are in screenshots/.

## Packaging

Repo prepared 22 Dec 2026: main.ts (Node 22, writes out/ + dossier.json),
LICENSE (MIT, SPDX line), README.md, game/, screenshots/, transcripts/.
vendor/makefun-game.ts ships as a clearly marked placeholder in this package:
the kit file itself was not downloaded during packaging, so it must be copied
in unchanged from the make.fun kit starter before submitting, and main.ts
switched to the kit's buildDossier as the starter does.
