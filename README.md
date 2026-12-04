# Let's play in home — SOS

A clean, responsive two-player version of the classic SOS paper game.

## Play
Open the published GitHub Pages site. Choose a board size (5×5, 7×7 or 10×10), select S or O, and tap an empty square. Players take turns. Every newly completed horizontal, vertical or diagonal SOS earns one point and keeps the scoring player's turn. The game ends when the board is full.

## Features
- Two players on one device
- 5×5, 7×7 and 10×10 boards
- SOS detection in horizontal, vertical and both diagonal directions
- Counts multiple SOS lines created by one move
- Extra turn after scoring
- Undo last move, restart and score summary
- Responsive layout, keyboard letter selection and reduced-motion support
- No accounts, backend, APIs, libraries or external assets

## Publish with GitHub Pages
In repository **Settings → Pages**, choose **Deploy from a branch**, select **main** and **/(root)**, then save. The game is a single static `index.html` file.

## Notes
The game runs entirely in the browser. It does not send or store player data.
