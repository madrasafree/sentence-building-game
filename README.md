# Sentence Building Game

An interactive web-based educational game that teaches Arabic sentence construction by having learners arrange words in the correct order. Built for the [Madrasa](https://madrasafree.com) curriculum.

## Overview

Players are presented with a set of scrambled Arabic words and must arrange them into a grammatically correct sentence. The game supports 9 different game sets with varying content, instant feedback, scoring, and sound effects.

## Features

- **Drag-and-click word arrangement** — click words to move them between the word bank and the answer area
- **Multiple valid orderings** — some sentences accept more than one correct word order
- **Instant feedback** — correct/incorrect response with the right answer shown on failure
- **Scoring** — 6 sentences per session; each wrong attempt costs a point
- **Timer** — tracks elapsed time per session
- **Sound effects** — with mute toggle (preference saved in localStorage)
- **Win/loss animations** — Lottie animation on win, emoji on loss
- **RTL support** — full right-to-left layout for Arabic text
- **Iframe embeddable** — auto-adjusts height via postMessage for embedding

## Tech Stack

- Vanilla JavaScript (ES6) + jQuery 3.6.0
- HTML5 / CSS3
- Lottie Player (win animation)
- Font Awesome 6.1.1 (icons)
- Abraham font family (Arabic typography)
- No build system — purely client-side

## File Structure

```
sentence-building-game/
├── data/
│   └── data.json       # Game content — 9 sets of Arabic sentences
├── fonts/              # Abraham Light & Regular OTF fonts
├── media/              # Audio files (correct, wrong, applause, etc.) and images
├── index.html          # Main game interface
├── iframe.html         # Iframe wrapper for embedding
├── script.js           # Game logic
└── style.css           # Styles
```

## Getting Started

No build step required. Serve the directory with any static file server.

**Using Python:**
```bash
python -m http.server 5501
```

**Using Node.js:**
```bash
npx http-server -p 5501
```

**Using VS Code Live Server:** The project is pre-configured for port `5501`.

Then open:
```
http://localhost:5501/index.html
```

## URL Parameters

| Parameter | Description              | Example            |
|-----------|--------------------------|--------------------|
| `id`      | Game set to load (1–9)   | `?id=3`            |

If no `id` is provided, game set 1 is loaded by default.

## Game Sets

| ID | Sentences |
|----|-----------|
| 1  | 10        |
| 2  | 10        |
| 3  | 0         |
| 4  | 10        |
| 5  | 10        |
| 6  | 10        |
| 7  | 10        |
| 8  | 10        |
| 9  | 70        |

## Embedding

Use `iframe.html` as a wrapper, or embed `index.html` directly. The game sends its rendered height to the parent frame via `postMessage` for seamless iframe sizing.

## Data Format

Each entry in `data/data.json` follows this structure:

```json
{
  "gameId": 1,
  "sentence": "Hebrew translation",
  "answer": "Arabic sentence with diacritics",
  "correct": ["word1", "word2", "word3"],
  "incorrect": ["distractor1", "distractor2"],
  "orders": [[0, 1, 2], [2, 1, 0]],
  "lesson": 1,
  "unit": 1
}
```

- `correct` — the words that form the sentence
- `incorrect` — distractor words shown alongside the correct ones
- `orders` — optional list of valid word orderings (indices into `correct`)

## Browser Support

Requires a modern browser with support for:
- ES6 (arrow functions, destructuring, template literals)
- Web Animations API
- `localStorage`
- `postMessage`
