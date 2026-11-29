Third-party libraries, vendored so the app works fully offline with no CDN:

- `chess.js` — chess.js 0.10.3, © Jeff Hlywa, BSD-2-Clause (licence header kept in the file).
- `stockfish.asm.js` — stockfish.js 10.0.2 (Stockfish by the Stockfish team, JS port by Nathan Rugg), GPL-3.0.
- `stockfish-19-lite-single.js` + `.wasm` — stockfish.js 19.0.1 lite single-threaded (Stockfish by the Stockfish team, WebAssembly port by Nathan Rugg / Chess.com), GPL-3.0. Used for best moves, hints, review and analysis; Stockfish 10 still plays the Elo-limited computer and is the fallback without WebAssembly.
