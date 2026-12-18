# 2048 for Muse Charm

The sliding-tile game 2048 for the [Muse Charm](https://www.meta.com/muse-charm/) (480×480), installable as a Muse Space on your own Charm.

Created by **Alex Brie**. Find him on [Threads](https://www.threads.com/@alexbrie) and [LinkedIn](https://www.linkedin.com/in/alexbrie).

2048 was created by [Gabriele Cirulli](https://play2048.co/) and released under the MIT License. This is an independent implementation written for the Charm's square screen: big tiles, swipe anywhere, no buttons on the main screen.

## Screenshots

How it looks on the Muse Charm, in a rendered bezel:

| Mid-game | High tiles | Long-press menu |
| --- | --- | --- |
| ![2048 on Muse Charm](screenshots/2048-charm.png) | ![2048 high tiles on Muse Charm](screenshots/2048-charm-high-tiles.png) | ![2048 menu on Muse Charm](screenshots/2048-charm-menu.png) |

## How it plays

- Swipe up, down, left or right anywhere on the screen. Tiles slide and equal tiles merge into their sum. Make the 2048 tile to win, then keep playing if you want.
- There are no buttons on the main screen. **Press and hold** anywhere for half a second to open the menu with **New game** and **Keep playing**.
- Every tile value has its own color, from pale cream 2s through gold 128, amber 256, burnt orange 512 and crimson 1024, to a near-black 2048 with gold numbers.
- Animations are deliberately snappy: 90ms slides, and a swipe mid-animation cuts straight to the next move, so fast play never waits.
- Your board, score and best score are saved, so closing the game and reopening it resumes where you left off.
- Full-screen 480×480 Charm layout, clear of the rounded corners and the top-centre camera. Arrow keys also work on desktop.

## Install it on your own Charm

1. **Send your Muse the link to this repo.**
2. **Tell your Muse: "Install 2048 for Charm — follow AGENTS.md."**
3. Your Muse builds the game as a Space in your own Muse account and shows you its card. **Tap the card** to open the game full-screen on your Charm.
4. **Keep it one tap away:** ask your Muse to put the game's card in a side chat called **Games**, and pin that chat. The card then lives in the pinned Games chat — open the chat, tap the card, and you're playing.

No account or sign-in is needed beyond your own Muse. The game runs entirely on your Charm as a Muse Space. It is a single self-contained `index.html` with no external assets, so it also plays in any browser.

## License

MIT — see `LICENSE`.
