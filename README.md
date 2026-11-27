# Chess Academy

A responsive, browser-based chess learning website.

## Quick publish with Vercel

1. Extract `chess-academy.zip` on your computer.
2. Open https://vercel.com/new and sign in.
3. Choose **Deploy from a template / import** if prompted, or use Vercel's static upload flow if available for your account.
4. If using GitHub: create a new repository, upload the contents of this folder, then import that repository in Vercel.
5. Framework preset: **Other**. Build command: leave blank. Output directory: `.` (the project root).
6. Deploy. Vercel will provide a public URL you can share.

## Features

- Legal chess moves and complete rules powered by chess.js.
- Castling, en passant, check, checkmate, stalemate and promotion.
- Five selectable AI levels using a local minimax/material-evaluation opponent.
- Opening library with ten introductory opening guides and move-by-move lesson lines.
- Coach hints, move history, undo, restart, board flip and local progress tracking.

## Notes

- The AI is a lightweight in-browser minimax opponent, not Stockfish.
- The app loads chess.js from jsDelivr and Google Fonts from Google Fonts, so an internet connection is required.
- Progress is stored in the current browser using localStorage. It is not synced between devices.
