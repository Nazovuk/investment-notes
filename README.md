# Investment Notes

Structured stock analysis and investment notes workspace (`by BizneScope / Nazov Ventures`).

![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg) ![Build: Passing](https://img.shields.io/badge/Build-Passing-brightgreen.svg)

## Overview

- Provides a lightweight Vite, React, and TypeScript dashboard for reviewing ticker-level investment notes.
- Supports configurable benchmark, timeframe, and risk-profile inputs for repeatable equity review.
- Compiles to a static production bundle suitable for self-hosting or Vercel deployment.

## Architecture

```mermaid
flowchart LR
  UI["React Dashboard (Vite)"] --> Notes["Structured Ticker Notes"]
  UI --> Build["Static Production Build (dist/)"]
```

## Quick Start

```bash
npm install
npm run dev
```

Verify types and build:

```bash
npm run typecheck
npm run build
```
