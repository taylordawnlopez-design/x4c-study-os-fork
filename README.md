# Taylor X4C (v12.0) — Custom Study OS for the Xteink X4 Classic
CrossPoint Reader (keeps e-book reading) customized for **Taylor X4C**: Paper Classic default theme (toggleable to Night Ink), clean classic 1-bit battery meter, Focus Mode enabled by default, trimmed `06 EXTRAS` hub (Sudoku, Minesweeper, literary Daily Quotes, 4 Reference Sheets, Sleep Screens, Diagnostics & Theme, built-in User Manual), and InkCards spaced-repetition study. Both projects are MIT licensed.

## Build
1. Push this repository (including `.github`) to GitHub.
2. Actions tab > Build X4 Classic firmware > Run workflow.
3. Download the `inkcards-x4c-firmware` artifact (`firmware.bin`).

## Install
Back up the stock firmware first. Easiest route: install official CrossPoint (X4 Classic) from its web flasher,
copy `firmware.bin` to the SD card, then use CrossPoint's SD firmware update in Settings.
X4 Classic only. Some China-market units block custom firmware.

## Decks
Copy `.deck` files to `/inkcards/decks/`. Make them with `tools/csv2deck.py`:
`python3 tools/csv2deck.py my.csv my.deck --name "My deck"` (columns: front, back, hint, notes).
For your own wrong answers, set hint to `wrong1|wrong2|wrong3`. Otherwise they come from other cards.

## Controls (bottom buttons, left to right)
| Screen | 1 | 2 | 3 | 4 |
|---|---|---|---|---|
| Deck list | Home | Open | Up | Down |
| Mode | Back | Study | Quiz | True/False |
| Study, answer shown | Again | Hard | Good | Easy |
| Quiz | A | B | C | D |
| True/False | True | False | | |
| Score | Done | Retry missed | | |

Side page-back button: go up one level. Study works with RTC or offline monotonic day mode. Quizzes don't change study scheduling.
See [USER_MANUAL.md](USER_MANUAL.md) for the complete owner's guide.
