# AGENTS.md — Installing 2048 for Muse Charm

**You are installing a finished game — 2048 for Muse Charm — as a Muse Space in the user's own Muse account. Follow this file exactly.**

## First: read before you create anything

- Read this file fully before creating anything.
- The game is a single self-contained file, `index.html`. There are no other app files, no links to rewrite, and no launcher to install: this repo is one game, one Space.
- It has no external assets or network calls. Board, score and best score persist in `localStorage`.

## The key fact: slugs belong to the installing account

- The game is **one Muse Space in the installing user's own Muse account** — not a shared page, not a file on the Charm.
- **The slug is assigned when the Space is created in that account, and it CAN differ from this repo's name** — name collisions, an existing Space with the same name, or a rename can all change it.
- The Charm device itself doesn't change the slug. Any Charm signed into the same Muse account sees the same Space, with the same slug.
- **Therefore: never assume a slug. Always use the slug the create call actually returned.**

## Install steps

### Step 1 — Create the game Space

Create one Space from `index.html` as the source for the app, with the Charm device target. **Record the actual slug** the Space was given:

| File | Actual slug |
|---|---|
| `index.html` (2048 for Charm) | _(fill in)_ |

Do not move on until the slug is recorded.

### Step 2 — Verify on the Charm

- Open the Space on the Charm and play: swipe in all four directions, confirm tiles slide and merge, the score updates, and a new tile appears after each move.
- Press and hold anywhere for half a second: the menu with **New game** and **Keep playing** must appear, and a swipe must never open it.
- Close and reopen the game: the board, score and best score must resume.
- Only report the game installed when it has been played on the device.

### Step 3 — Optional final step: quick access on the Charm

After verification, offer to set up quick access (or just do it if the user asked): create a side chat named **"Games"**, send the game's open card into that chat, and tell the user to pin the chat. The game card then lives in the pinned Games chat, always quick and easy to find on their Charm.

## Do not redesign while installing

Do not change gameplay, layout, colors or styling while installing. This file is a finished build, fitted to the Charm's 480×480 screen, clear of the rounded corners and the top-centre camera, swipe-only with the menu behind a long press, and 90ms tile animations. There are no edits authorised during install. If something doesn't fit or doesn't work on the device, report it — don't quietly restyle it.
