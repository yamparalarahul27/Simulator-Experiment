# YDEX

Learn DEX trading by running the cases yourself: a trading case simulator for order types, liquidation and risk, in light and dark themes.

## Live Apps
- Trading Case Simulator (this repo): [https://simulator-experiment.vercel.app](https://simulator-experiment.vercel.app)
- Main app: [https://deriverse.vercel.app](https://deriverse.vercel.app)
- Supporting app (Concept DJ Playground): [https://conceptdj.vercel.app/playground](https://conceptdj.vercel.app/playground)
- Supporting app repo: [https://github.com/yamparalarahul27/ConceptDJ](https://github.com/yamparalarahul27/ConceptDJ)

## Demo Video
Watch the product walkthrough: [https://youtu.be/odKifzz8NbI](https://youtu.be/odKifzz8NbI)

## Overview
YDEX opens on the Trading Case Simulator (`/simulator`). You build an order or a leveraged position, run it, and watch what happens to it as the price moves. Prices come from a live feed and can be overridden by hand to test a case.

The project started as a trading analytics and journal experience for Solana DEX traders. Those components are still in `src/components/features`, but the current build routes only the simulator and its supporting pages.
Main Screens PDF Doc: [https://drive.google.com/file/d/1rKDJrtJwz-4fTcpLxoxOmnGv8XXFQblV/view?usp=drive_link](https://drive.google.com/file/d/1rKDJrtJwz-4fTcpLxoxOmnGv8XXFQblV/view?usp=drive_link)

## Features
- **Spot, order types**: Market, Limit, Stop Market, Stop Limit, Iceberg, TWAP, Trailing and OCO, each with a guided simulation case, an order flow diagram, a trade summary and a draggable market price scale
- **Futures, liquidation**: a liquidation simulator, a cross and isolated wallet sandbox, and netting with TP/SL (funding rate and leverage are marked as coming soon)
- Live prices with manual override, USD and INR display, sound toggle
- Light and dark themes, laid out for phone, tablet and desktop
- Supporting pages: `/help`, `/roadmap`, `/perks`, `/challenges`, `/exchange-manager`, and `/admin` (off unless `NEXT_PUBLIC_ADMIN_ENABLED=true`)
- Premium/Vibrant UI components (CardWithCornerShine, GlassmorphismNavbar, LivePulseIndicator)

## Tech Stack
- Next.js 16 (App Router), React 19, TypeScript
- Tailwind CSS v4, shadcn styles, next-themes, next-intl
- Storybook and Vitest
- Supabase (PostgreSQL, auth) for persistence
- Solana Web3 + Helius/@deriverse/kit (planned/optional)

## Getting Started
```bash
npm install
npm run dev
# open http://localhost:3000
```

## Scripts
- `npm run dev`: start the Next.js dev server
- `npm run build`: production build
- `npm run lint`: lint the codebase
- `npm run storybook`: component workshop on port 6006
- `npx vitest run --project unit`: unit tests

## Environment
The simulator runs without any environment variables. To set them, copy `.env.example` to `.env.local` (examples):
```
NEXT_PUBLIC_RPC_HTTP=https://api.devnet.solana.com
NEXT_PUBLIC_SUPABASE_URL=...
NEXT_PUBLIC_SUPABASE_ANON_KEY=...
```
Check `Documents/deployment.md` for production envs.

## Documentation
- `Documents/document-index.md`: index of all project docs
- `Documents/architecture.md`: system overview
- `Documents/design-uiux.md` and `frontend.md`: UI patterns, tokens and frontend guidelines
- `Documents/database.md`: Supabase schemas and caching
- `Documents/process.md`: workflow and agent skills
- `Calculation_logic.md`: how the trading metrics are derived

## Credits
- Designed & Engineered by **Yamparala Rahul**
- Telegram / X: **@yamparalarahul1**
- Made for Superteam Earn bounty: [Design trading analytics dashboard with journal and portfolio analysis](https://superteam.fun/earn/listing/design-trading-analytics-dashboard-with-journal-and-portfolio-analysis)
