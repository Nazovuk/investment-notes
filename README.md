# Investment Notes

**Structured stock analysis and investment notes workspace**

A lightweight Vite, React, and TypeScript dashboard for reviewing ticker-level equity notes with configurable benchmark, timeframe, and risk-profile inputs. Compiles cleanly to a static production bundle for Vercel or self-hosting.

![License](https://img.shields.io/badge/license-MIT-blue.svg)
![Build](https://img.shields.io/badge/build-passing-brightgreen.svg)

## Preview

![Investment Notes preview](./docs/screenshots/preview.png)

## Features

- **Ticker Analysis Workspace** - Clean dashboard for reviewing equity notes and symbol metrics
- **Benchmark & Risk Controls** - Configurable benchmark (`^GSPC`), timeframe, and risk-profile inputs
- **Serverless API Layer** - Lightweight `api/` route integration for live quote fetching on Vercel
- **Fast Static Build** - Zero-config Vite production bundle targeting `dist/`

## Tech Stack

| Layer | Technology |
|-------|------------|
| Frontend | React, TypeScript, Vite, Tailwind CSS |
| Serverless API | Vercel Functions (`api/`) |
| Deployment | Vercel |

## Project Structure

```text
investment-notes/
├── api/            # Serverless endpoints
├── public/         # Static assets
├── src/            # Dashboard components and utilities
├── vercel.json     # Vercel build/route config
└── vite.config.ts  # Vite configuration
```

```mermaid
flowchart LR
  UI["React Dashboard (Vite)"] --> API["Serverless API (api/)"]
  UI --> Build["Static Production Build (dist/)"]
```

## Quick Start

```bash
npm install
npm run dev
npm run typecheck
npm run build
```

## License

MIT — see [LICENSE](./LICENSE).
