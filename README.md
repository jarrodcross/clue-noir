# Clue Noir

A daily case file of puzzles with a film noir look. Three games, one new puzzle each per day:

- **Cryptic** – one cryptic clue a day, rated out of 10, with leads, a read-aloud button and an explanation. There are 343 clues, so the list repeats after about eleven months.
- **Sudoku** – one 9×9 grid a day with notes, undo, hints and mistake checking.
- **Safecracker** – find the hidden five-letter word in six tries.

Each game has three levels, set in Settings: easy, medium and hard. Every level has its own puzzle each day.

Also included: help with animated explainers for each game, settings, a pencil entry sound, and a high-contrast low vision mode with spoken feedback.

## Play

**https://jarrodcross.github.io/clue-noir/**

## Install on your phone

1. Open the link above in Chrome (Android) or Safari (iPhone).
2. Android: menu ⋮ → **Add to Home screen** (or **Install app**). iPhone: Share → **Add to Home Screen**.
3. Open it from the new icon. After the first visit it also works offline.

## Download the files

Use **Code → Download ZIP** on the repository page. The game is plain HTML, CSS and JavaScript with no build step; it needs to be served over http(s) (for example with `python3 -m http.server`) rather than opened as a file, so the sound and word list can load.

## Files

| File | What it is |
| --- | --- |
| `index.html` | The whole game: markup, styles and script |
| `clues.js` | The 343 cryptic clues, in the order they appear |
| `words.txt` | Five-letter words accepted as Safecracker guesses |
| `scribble.wav` | Pencil sound played when a letter or number is entered |
| `splash.jpg`, `icon.png`, `icon-512.png` | Opening screen and app icon |
| `manifest.webmanifest`, `sw.js` | Make the game installable and playable offline |
| `version.json` | The current build number, which the game checks to offer updates |

## Updates

An installed copy never needs reinstalling. It loads the latest files whenever it opens with a connection, and shows an "Update now" bar if a newer version arrives while it is open. The version number is at the bottom of Settings, with a "Check for updates" button.

## Feedback

Found a clue that feels unfair, or something that does not work? [Open an issue](https://github.com/jarrodcross/clue-noir/issues/new). Each solved puzzle in the game also has its own report link. Please do not post answers.

## Notes

- Progress and settings are saved in the browser on the device you play on.
- The read-aloud features use the browser's built-in speech voice.

## Credits

- Pencil sound: "Pencil Scribble (9)" by JellyDaisies, from [Freesound](https://freesound.org/s/761665/), Creative Commons 0.
- Safecracker guess list derived from the en_US Hunspell dictionary (SCOWL).
