# AI Developer Hub — Vercel deployment

The AI Developer Hub is a React and TypeScript workspace for common software-development tasks. Its Vercel deployment is built from the [`deploy-vercel` branch](https://github.com/Error-cracker-1/AI-Developer-Hub/tree/deploy-vercel).

- **Live application:** [ai-developer-hub-ashy.vercel.app](https://ai-developer-hub-ashy.vercel.app/)
- **Source branch:** [`deploy-vercel`](https://github.com/Error-cracker-1/AI-Developer-Hub/tree/deploy-vercel)

## What it does

The app provides AI-assisted code generation, code explanation and debugging, README writing, release-note drafting, and browser-local project organization. The Gemini-backed API is implemented as Vercel Functions.

## Technology

React, TypeScript, Vite, Tailwind CSS, Lucide icons, Vercel Functions, and the Gemini API.

## Deploy on Vercel

1. Import `Error-cracker-1/AI-Developer-Hub` as a Vercel project.
2. Select `deploy-vercel` as the project's Production Branch so production deploys use this app's branch rather than the solver branch.
3. Use the repository root as the project root, the Vite build command `npm run build`, and `dist` as the output directory.
4. Add `GEMINI_API_KEY` in the Vercel project's Environment Variables for the environments where the AI API should run. Keep it server-side; do not expose it as a `VITE_` variable or commit it.
5. Deploy. Vercel can automatically create production deployments when changes are pushed to its configured production branch.

The app uses the `gemini-3.5-flash-lite` model. API availability and quotas are controlled by the associated Google AI project.

### Pull-request previews

The `deploy-vercel` branch includes a GitHub Actions workflow for preview deployments on pull requests targeting that branch. It checks the Vercel project binding, builds and deploys a preview, and smoke-tests the deployed URL. The workflow requires a repository Actions secret named `VERCEL_TOKEN`; its credentials are not exposed to fork pull requests.

## Run locally

Use a current Node.js LTS release:

```bash
npm install
npm run dev
```

To run the Vercel Functions locally, install the Vercel CLI and run:

```bash
npm run vercel:dev
```

For local API testing, set `GEMINI_API_KEY` in `.env.local`. Do not commit this file.

## Security notes

The Gemini key is read by the serverless function and is not embedded in frontend JavaScript. Requests are validated and prompt size is limited. Review and test generated code before using it, and monitor API usage in the Google AI project.
