# Agent Arena Labs — Agent Arena

> A competitive grid arena where two AI agents battle in real time. You control one agent using keyboard; the AI opponent uses a deterministic strategy. First to 10 captures wins.

**Demo:** [https://georgezero.github.io/vibe-hackathon-alpha-team-10-agent-arena](https://georgezero.github.io/vibe-hackathon-alpha-team-10-agent-arena)
**Hackathon:** Vibe Hackathon 2025 · Team 10
**License:** MIT

## Team

- **Indigo Walker** — AI Systems
- **Jordan Hall** — Backend
- **Kyle Young** — Frontend

## Installation

```bash
npm install
```

## Run

```bash
npm run dev
```

Open [http://localhost:5173](http://localhost:5173) in your browser.

Or open `index.html` directly — no build step required for the base game.

## Build for Production

```bash
npm run build
```

Output goes to `dist/`.

## How to Play

WASD to move — capture tiles before the AI does.

## Architecture

See [docs/architecture.md](docs/architecture.md) for full design notes.

## Agent Development Notes

See [AGENTS.md](AGENTS.md) for instructions on working with this repo using AI coding agents.

See [docs/prompts.md](docs/prompts.md) for the key prompts used during development.

## Known Limitations

AI opponent uses greedy strategy only. No ML-based opponent yet. Two-player local mode planned.

## Sample Data

See [sample-data/](sample-data/) for example game states and test fixtures.
