# Chess Insight

Finds the mistake patterns in your Chess.com and Lichess games.

**Use it:** https://rheg-bit.github.io/chess-insight/

Enter a Chess.com and/or Lichess username, choose a period and time controls, and press **Fetch and analyse**. Every one of your moves is checked with the Stockfish engine (running in your own browser), and your mistakes are grouped into themes such as hanging pieces, missed forks, missed mates, time trouble and weak openings, with example positions from your own games.

**Over-the-board games:** switch to the *Over-the-board* tab to scan a handwritten scoresheet from a photo, paste a PGN or type the moves. You're asked for the time control on import, and games are kept in your OTB game library for future analysis.

The scoresheet reader uses the open-source handwriting model [chess-ocr-bilstm](https://huggingface.co/GerhardTrippen/chess-ocr-bilstm) by Gerhard Trippen (MIT licence), run in the browser with ONNX Runtime Web, and only ever picks legal moves. Chess pieces are the cburnett set by Colin M.L. Burnett (GPLv2+ / CC BY-SA 3.0), as used by Lichess. Opening names come from [lichess-org/chess-openings](https://github.com/lichess-org/chess-openings) (CC0).

Everything runs in the browser: games are fetched directly from the public Chess.com and Lichess APIs, nothing is sent anywhere else, and analysed games are cached in your browser.
