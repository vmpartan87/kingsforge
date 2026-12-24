# Kingsforge

*Chess, forged your way* – a mobile browser chess game where you make the rules.

## Features

- **Board size** anywhere from 6×6 to 12×12, adjusted with sliders
- **Piece editor**: set up both armies freely – several kings, extra pieces, handicaps
- **Fairy pieces**: archbishop (bishop + knight), chancellor (rook + knight), amazon (queen + knight)
- **Rules**: checkmate / last king standing / capture all kings, castling, pawn double step, en passant, forced capture, 50-move rule, promotion choices, who moves first
- **Computer opponent** with 15 levels (runs in a background thread, the screen never freezes)
- **Board battles**: every capture becomes a knightly duel on the board. The camera moves in (also at edges and corners), both pieces salute, and then they fight: parries, dodges, locked weapons or a flurry of blows, until the attacker gathers strength for the final strike. Each piece fights its own way (pawn: little sword, knight: greatsword, bishop: spear, rook: brute force, queen: magic, king: scepter) and there are fourteen ways to fall, from a clean cut or a toppled piece to turning to stone, ice, ash or light. Drawn on a single canvas so every movement flows from the one before. Tap the board to skip.
- **Two languages**: English and Finnish, switched with the flags on the main menu (the game starts in the phone's language)
- Two players on one device, hints, undo, saved custom variants
- 11 ready-made variants (Capablanca, mini chess, giant chess, peasants' revolt …)

## Publishing on GitHub Pages

1. Create a new public repository on GitHub, e.g. `kingsforge`.
2. Upload the files in this folder to the repository root (*Add file → Upload files*).
3. *Settings → Pages → Source: Deploy from a branch → main / (root) → Save*.
4. After a minute the game is live at `https://<username>.github.io/kingsforge/`.
5. On iPhone: open the address in Safari → Share → *Add to Home Screen* to play full screen from its own icon.

Everything lives in a single `index.html` – no server and no external libraries needed.
