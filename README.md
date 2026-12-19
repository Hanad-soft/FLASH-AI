# FLASH AI — Learn Faster. Remember Longer.

A responsive AI flashcard generator and spaced repetition learning web application built with HTML5, CSS3, and Vanilla JavaScript.

## Contents

- `index.html` — Complete self-contained FLASH AI web application (Dashboard, AI Flashcard Generator, My Flashcard Decks, Study Mode, Spaced Repetition with SM-2, Progress & Statistics, and Settings).

## Running Locally

Open `index.html` directly in any modern browser, or serve it with any static web server:

```bash
python3 -m http.server 8000
```

Then visit `http://localhost:8000`.

## Features

- **Offline Storage:** Saves decks, flashcards, and review progress locally via IndexedDB (with `localStorage` fallback).
- **AI Flashcard Generation:** Supports pasted text, PDF extraction (PDF.js), TXT/Markdown uploads, and topic prompts. Ready to connect to a Cloudflare Workers endpoint in **Settings** (`POST /api/generate`) without exposing private API keys in frontend code.
- **Spaced Repetition:** Adaptive SM-2 scheduling with upcoming forecast charts and review history.
- **Keyboard Shortcuts:** `Space` to flip, `1`–`4` to rate (Again / Hard / Good / Easy), `←`/`→` to navigate, `S` to shuffle, `/` to search, and `?` for the shortcuts guide.
