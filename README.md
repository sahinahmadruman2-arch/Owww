# The Guti

A two-player local strategy game played on a 3 × 3 board.

## How to play
1. Each player takes turns placing three pieces on empty stops.
2. After all six pieces are placed, players move one piece at a time along a connected line to a neighbouring stop.
3. If the destination stop is occupied by the opponent, moving there captures that piece and your piece takes its place.
4. Capture all three opponent pieces to win.

Horizontal and vertical neighbouring stops are connected. Diagonal movement is connected only between a corner and the centre. You cannot move onto your own piece.

## Features
- Two players on one device
- Nine stops on a 3 × 3 board
- Placement and movement phases
- Capture by moving onto an adjacent opponent piece
- Undo, restart, turn indicators and piece counters
- Responsive mobile-first layout and motion-reduction support
- No backend, accounts, APIs, libraries or external assets

## Publish with GitHub Pages
In repository **Settings → Pages**, choose **Deploy from a branch**, select **main** and **/(root)**, then save. The game is a single static index.html file.

The game runs entirely in the browser. It does not send or store player data.
