# Gravity Flap

A browser arcade game built with React, TypeScript, and Vite. Flip gravity to navigate obstacles and build a high score.

## Features

- Keyboard, mouse, and touch input for gravity changes
- Difficulty and visual theme selectors
- Best score saved in browser local storage
- Sample leaderboard data and optional Gemini-generated game-over commentary

The leaderboard is currently sample data, not a shared online leaderboard.

## Run locally

Requires Node.js and npm.

```bash
git clone https://github.com/deeperzz8356/GravityFlap.git
cd GravityFlap
npm install
npm run dev
```

Vite is configured to use port 3000. To build the app, run `npm run build`.

The existing Gemini integration reads `GEMINI_API_KEY` and embeds its value into client-side code via Vite. **Do not use a real secret in a public build.** The implementation includes a fallback message when no key is configured; its end-to-end behavior has not been verified in this review.

## Project structure

- `App.tsx` — menus and game state
- `components/GameCanvas.tsx` — canvas gameplay
- `services/` — commentary and sound services
