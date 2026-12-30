# Common Thread

A daily word puzzle. Every object in the set was chosen for one reason. Can you work out what it was?

**Play:** https://pat-gallagher.github.io/Common-Thread/

## How to play

- Each day there are two games: an easy one, then a harder one.
- You start with six objects. Type the rule that links them all.
- Each hint adds three more objects. You can use two hints per game.
- Guess as often as you like. Repeated guesses aren't counted.
- Press **Reveal** if you're stuck.
- After both games, see your guesses, hints and the rule for each.

## Features

- A difficulty bar for each puzzle
- Your most recent guess shown under the answer box
- Tiles shake on a wrong guess and turn green on a correct one
- New puzzles at midnight, based on the date on your device
- Light and dark mode

## Files

| File | What it does |
| --- | --- |
| `index.html` | The game's layout, style and logic |
| `puzzles.js` | The puzzles |

Both files need to be in the same folder. There's nothing to install or build. To play locally, open `index.html` in a browser.

## Editing puzzles

Each puzzle in `puzzles.js` is one line:

```js
["They are all red", /\bred\b/, "Strawberry,Cherry,...", 10]
```

1. The rule shown to the player
2. The pattern a guess must match to be correct (write it in lowercase)
3. Twelve objects, separated by commas. The first six show at the start, and each hint adds three.
4. Difficulty from 0 (easy) to 100 (hard)

There are two lists: easy puzzles first, then harder ones. Keep both lists the same length. There are currently 14 days of puzzles, after which they repeat.

## Known limits

- Answers are checked by keyword, so a correct guess worded differently may be marked wrong.
- Answers are visible in `puzzles.js`.
- Progress isn't saved. Reloading the page starts the day's games again.
