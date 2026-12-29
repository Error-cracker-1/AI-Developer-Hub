# AI Developer Hub

## GitHub Actions

[![AI Developer Hub Tags and Releases](https://github.com/Error-cracker-1/AI-Developer-Hub/actions/workflows/ai-hub-tags-and-releases.yml/badge.svg?branch=deploy-vercel)](https://github.com/Error-cracker-1/AI-Developer-Hub/actions/workflows/ai-hub-tags-and-releases.yml)
[![README Generator (AI Developer Hub)](https://github.com/Error-cracker-1/AI-Developer-Hub/actions/workflows/readme-generator.yml/badge.svg?branch=deploy-vercel)](https://github.com/Error-cracker-1/AI-Developer-Hub/actions/workflows/readme-generator.yml)
[![Sync feature flags lockfile](https://github.com/Error-cracker-1/AI-Developer-Hub/actions/workflows/sync-feature-flags-lockfile.yml/badge.svg?branch=deploy-vercel)](https://github.com/Error-cracker-1/AI-Developer-Hub/actions/workflows/sync-feature-flags-lockfile.yml)
[![Deploy Vercel](https://github.com/Error-cracker-1/AI-Developer-Hub/actions/workflows/vercel-deploy.yml/badge.svg?branch=deploy-vercel)](https://github.com/Error-cracker-1/AI-Developer-Hub/actions/workflows/vercel-deploy.yml)



A React and TypeScript workspace for common software-development tasks, with a Gemini-powered serverless API. This branch (`deploy-vercel`) targets the live application deployment.

- **Live application:** [ai-developer-hub-ashy.vercel.app](https://ai-developer-hub-ashy.vercel.app/)
- **Source branch:** [`deploy-vercel`](https://github.com/Error-cracker-1/AI-Developer-Hub/tree/deploy-vercel)

## Features

- **Generate code** across programming languages and stacks.
- **Explain code** and technical concepts.
- **Debug code** with likely causes and suggested fixes.
- **README writer** for GitHub project documentation.
- **Release notes** with structured Markdown and emoji headings.
- **Project organizer** with projects saved in the current browser.

## Deploy on Vercel

1. Import `Error-cracker-1/AI-Developer-Hub` as a Vercel project.
2. Select `deploy-vercel` as the project's Production Branch so production deploys use this branch.
3. Keep the detected Vite framework, repository root, default build command (`npm run build`), and output directory (`dist`).
4. In the Vercel project, open **Settings → Environment Variables**.
5. Add `GEMINI_API_KEY` with your Gemini API key. Keep it server-side: **do not** name it `VITE_GEMINI_API_KEY` and do not commit it to GitHub.
6. Deploy. Vercel can automatically create production deployments when changes are pushed to its configured production branch.

The app uses the stable, cost-conscious `gemini-3.5-flash-lite` model. Model availability and usage limits depend on the Google AI project and its quota.

### Pull-request previews

The `deploy-vercel` branch includes a GitHub Actions workflow for preview deployments on pull requests targeting that branch. It checks the Vercel project binding, builds and deploys a preview, and smoke-tests the deployed URL. The workflow requires a repository Actions secret named `VERCEL_TOKEN`; its credentials are not exposed to fork pull requests.

## Run locally

Requires a current Node.js LTS release.

```bash
npm install
npm run dev
```

To test the serverless API locally, install the Vercel CLI and run:

```bash
npm run vercel:dev
```

Set `GEMINI_API_KEY` in a local `.env.local` file for local API testing. Do not commit that file. The included `.gitignore` excludes environment files.

## Security notes

- The Gemini key is read only by the serverless function; it is never embedded in frontend JavaScript.
- Requests are validated and prompt size is limited.
- Review generated code and test it before using it in production.
- Configure usage limits and monitor API usage in your Google AI project to reduce unexpected consumption.

## Tech stack

React, TypeScript, Vite, Tailwind CSS, Lucide icons, Vercel Functions, and the Gemini API.

## Deployment guide

See [Vercel deployment guide](docs/AI-Developer-Hub-Vercel-Deployment.md) for branch-specific Vercel setup, API configuration, and local development instructions.
# AI-Developer-Hub
An AppDeploy App From ChatGPT connector

## Project guides

This repository contains two Vercel applications on separate branches:

- [AI Developer Hub — Vercel deployment](docs/AI-Developer-Hub-Vercel-Deployment.md)
- [TwistLab — Rubik's Cube Solver](docs/TwistLab-Rubiks-Cube-Solver.md)

See the [project guide index](docs/README.md) for live links and branch references.
