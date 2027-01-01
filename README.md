# puzzle-updates

Pictures, films and updates for a calm jigsaw puzzle game for Android.

- **Install the game:** [Puzzle.apk](https://raw.githubusercontent.com/scl962Chesser/puzzle-updates/main/Puzzle.apk) (Android 8 or newer)
- `puzzles/` the pictures, three sizes for every puzzle
- `films/` the short films that play when a puzzle is finished
- `private/` puzzles for single players, encrypted
- `catalog.json` the list of everything, `signatures/` its signatures

The game reads the catalogue when it opens and fetches only what is new. It accepts a catalogue only with the right signature, and a file only with the right check sum, so a change made here by anybody else has no effect on the game.

The pictures and films were made with AI tools.
