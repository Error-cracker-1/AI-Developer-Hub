# TwistLab — Rubik's Cube Solver

TwistLab is a responsive browser-based 3×3 cube solver and training studio. This deployment is built from the [`rubics-cube-solver` branch](https://github.com/Error-cracker-1/AI-Developer-Hub/tree/rubics-cube-solver).

- **Live application:** [rubicscubesolver.vercel.app](https://rubicscubesolver.vercel.app/)
- **Source branch:** [`rubics-cube-solver`](https://github.com/Error-cracker-1/AI-Developer-Hub/tree/rubics-cube-solver)

## Features

- Edit a six-face sticker net; fixed centers and color-count validation help catch invalid input.
- Generate random 20-move scrambles and solve a valid cube with the `cubejs` two-phase solver.
- Follow a solution move by move with previous/next navigation, autoplay, speed controls, and copyable notation.
- Use the interactive 3D cube and flat sticker net, with undo and redo controls.
- Practice with a timer, 15-second inspection, +2 and DNF penalties, rolling Ao5/Ao12 statistics, personal bests, CSV export, and a searchable algorithm library.
- Solve locally in the browser without an account or API key. The optional AI Cube Assistant is separate from the solver and requires its server-side Gemini API configuration.

## Cube notation

- `R`, `U`, `F`, `D`, `L`, and `B` turn the named face clockwise.
- An apostrophe, as in `R'`, means counter-clockwise.
- `2`, as in `R2`, means a half-turn.

Clockwise direction is judged while looking directly at the face being turned.

## Deploy on Vercel

This is a separate Vercel app from the AI Developer Hub, despite sharing the same Git repository.

1. Import `Error-cracker-1/AI-Developer-Hub` as a separate Vercel project.
2. Select `rubics-cube-solver` as that project's Production Branch.
3. Use the repository root, the Vite build command `npm run build`, and `dist` as the output directory.
4. Deploy. Configure the project's production branch in Vercel so pushes to `rubics-cube-solver` update this application.

The cube solver does not need a server API key. If the optional AI Cube Assistant is enabled, configure `GEMINI_API_KEY` as a server-side Vercel Environment Variable for its API function. Never put the key in a `VITE_` variable or in source control.

## Run locally

Requirements: Node.js 20+ and npm.

```bash
npm install
npm run dev
```

Create and preview a production build with:

```bash
npm run build
npm run preview
```

## Implementation notes

The UI is built with React, TypeScript, Vite, and Tailwind CSS. The `cubejs` library performs cube-state solving in the browser. Cube stickers and validation helpers live in `src/lib`; UI pieces such as the cube net, 3D view, move controls, solution steps, and training features live in `src/components`.

QA scenario definitions are maintained in `tests/tests.json`.
