# Investment Notes

StockLab Pro investment notes and stock analysis dashboard built with Vite, React, and TypeScript.

## Architecture

```mermaid
flowchart LR
  UI["React Dashboard (Vite)"] --> Notes["Structured Stock Notes"]
  UI --> Build["Static Production Build (dist/)"]
```

## Local Development

```bash
npm install
npm run dev
```

## Build & Verification

```bash
npm run typecheck
npm run build
```

## Vercel

- Framework: Vite
- Build command: `npm run build`
- Output directory: `dist`
- Production branch: `main`

## License

MIT — see [LICENSE](./LICENSE).
