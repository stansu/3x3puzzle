# Puzzle Studio · 3×3 sliding puzzle

> 🌐 English | [繁體中文](README.zh-TW.md)

[![Live demo](https://img.shields.io/badge/demo-live-bf5a35?style=flat-square)](https://stansu.github.io/3x3puzzle/)
![Single file](https://img.shields.io/badge/build-single%20HTML%20file-211d18?style=flat-square)
![No backend](https://img.shields.io/badge/backend-none-3f6553?style=flat-square)

Upload a photo, cut it into nine pieces, and slide them back into the complete picture. One HTML file, no install, no backend; the photo is processed only in the browser and never uploaded.

### ▶ Play online: [stansu.github.io/3x3puzzle](https://stansu.github.io/3x3puzzle/)

![Mobile preview](preview-mobile.jpg)

## Features

**Game**

- Upload a photo from the phone gallery or computer; centre-crop to a square automatically
- Drag and drop an image, or paste from the clipboard
- Three input methods: click, swipe, arrow keys
- Move count, timer and best records (stored in the browser)
- **Show original**, reshuffle, confetti on completion
- Responsive layout for phones, tablets and desktop

**Tutorial and solver**

- **How to play**: shown automatically on first visit and available later from the button; covers three steps, the layer-by-layer method and tips
- **Hint one move**: A* finds the shortest path and highlights only the next move, with a translucent preview in the blank square
- **Show solution**: lists every move with a tile thumbnail; **Auto demo** plays the whole solution
- Rounds that used hints are not eligible for best records; timer and move count still run

<img src="preview-guide.jpg" alt="How to play panel" width="330" />

## How to play

1. Upload a photo (or use the default "dusk ridge" artwork).
2. Click a tile next to the blank to slide it in; you can also swipe in the direction you want to move, or use the arrow keys.
3. The puzzle is complete when all eight tiles are home; the timer starts with the first move.

| Action | Description |
| --- | --- |
| Slide a tile | click a tile next to the blank |
| Gesture | swipe on the board in the direction you want to move |
| Keyboard | arrow keys slide tiles (`Esc` closes popovers) |
| Show original | temporarily view the full photo |
| Reshuffle | keep the current photo and start a new round |
| How to play | open the tutorial panel |
| Hint one move | highlight the next tile and its destination |
| Show solution | show the shortest path, auto-demo it, or follow it yourself |

## The layer-by-layer method

```text
① ① ①      ① top row: top-left → top-middle → top-right
② ③ ③      ② left column: middle-left → bottom-left
② ③ ·      ③ finish the last 2×2 by cycling the blank
```

1. **Finish the top row.** Do not disturb it afterwards; only move the bottom two rows.
2. **Finish the left column.** Fix each tile as it lands.
3. **Rotate the last 2×2.** Cycle the blank around the remaining three tiles and they fall into place.
4. **Stuck?** Press **Hint one move** for the next move, or **Show solution** for the computed shortest path.

Tip: chase one tile at a time to the tile beside its target, then push it in. If you lose track, press **Show original** to compare corner colours and lines.

## How hints and solutions work

- The solver uses **A\*** with Manhattan distance as the heuristic, so it finds the guaranteed shortest path (3×3 is at most 31 moves; typically a few milliseconds).
- **Hint one move** highlights only the next move: the source tile glows and the blank shows a translucent destination preview.
- **Show solution** lists the full path; **Auto demo** plays it step by step and stops if pressed again.
- Using a hint or viewing the solution marks the round as assisted and excludes it from best records.

## Run locally

Double-click `index.html` and open it in a browser — no install or server required. Or serve it:

```bash
python3 -m http.server 8000
# then open http://localhost:8000
```

## Deploy to GitHub Pages

The current version is live at <https://stansu.github.io/3x3puzzle/>. To host your own:

1. Create a **public repository** and put `index.html` (plus `README.md` and preview images) in the root.
2. Repository → **Settings → Pages**.
3. Build and deployment:
   - Source: **Deploy from a branch**
   - Branch: `main`, Folder: `/ (root)`
4. **Save** and wait 1–2 minutes; the URL is `https://<user>.github.io/<repo>/`.

## Project structure

```text
index.html          complete app (HTML / CSS / JS inline)
README.md           this file
README.zh-TW.md     Chinese README
preview-mobile.jpg  mobile preview
preview-guide.jpg   how-to-play preview
```

## Analytics and privacy

Uses [GoatCounter](https://www.goatcounter.com/) for anonymous statistics: **no cookies, no personal data, and no access to your photo**.

Events: `game-start`, `game-win`, `game-win-assisted`, `hint`, `solution`, `auto-demo`, `upload-photo`, `guide-open`.

- To disable completely, delete the two GoatCounter script tags in `<head>`.
- Photos are processed locally with Canvas and never uploaded. Do not put private photos in the repository; the default artwork is drawn by code.
- Best times are stored in `localStorage` on each device.
- GoatCounter receives only the page path, event name, referrer and device info — no photo, filename or personal data — and sets no cookie. Requests are suppressed on `file://`, `localhost`, `?debug`, `?nogc`, or after opting out via GoatCounter.

## Customise

- Accent/background colours: CSS variables in `:root` in `index.html` (e.g. `--accent`).
- Default artwork: `makeDefaultArtwork()`.
- Solver: `solvePuzzle()` is A*; adjust the heuristic or search limit.
- Analytics: change the `data-goatcounter` URL or delete the script.

## Developer helpers

- `?noguide`: skip the automatic first-visit tutorial.
- `?nogc`: do not send GoatCounter events for this visit.
- `?debug`: expose `window.__puzzleDebug` (and disable analytics):

```js
__puzzleDebug.getState();          // board, moves, complete, hint-used
__puzzleDebug.solve();             // shortest path for the current board (tile numbers)
__puzzleDebug.hint();              // show the next hint and return its text
__puzzleDebug.setBoard([0,1,2,3,4,5,6,8,7]); // set a board (debugging)
__puzzleDebug.openGuide();         // open the tutorial
__puzzleDebug.autoSolve();         // play the solution automatically
```

## Tests and verification

This is a single HTML file with no automated test suite. Use `?debug` to verify the solver and state:

```js
__puzzleDebug.setBoard([0,1,2,3,4,5,6,8,7]);
__puzzleDebug.solve();          // should return the shortest path
__puzzleDebug.getState();       // board, moves, complete, hint-used
```

Manual checks: photo upload and drag-and-drop, click/swipe/arrow keys, hint, show solution and auto-demo, completion effects, best records (hint rounds excluded), offline reload, mobile and desktop layouts.

## Browser support

Modern Chrome, Edge, Firefox and Safari; touch gestures require Pointer Events.

## License

No license file yet. See the repository for the current status.
