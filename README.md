# MemeScout: meme coin discovery and ranking API

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![TypeScript](https://img.shields.io/badge/TypeScript-5-blue)](https://www.typescriptlang.org/)
[![NestJS](https://img.shields.io/badge/NestJS-10-E0234E)](https://nestjs.com/)
[![Prisma](https://img.shields.io/badge/Prisma-5-2D3748)](https://www.prisma.io/)

A NestJS and PostgreSQL backend for listing, scoring and tracking meme coins. A learning project.

**[Showcase page](https://prateeekphukar.github.io/meme-coin-showcase/)** · **[Quick start](#quick-start)** · **[Endpoints](#endpoints)**

> [!IMPORTANT]
> **It uses sample data.** The sync jobs write placeholder and random values, and aren't connected to DexScreener, CoinGecko or any exchange yet. Don't use the output for trading decisions. The API also has **no sign-in**, so don't put it on the public internet as it is.

## What works

- Token list, top tokens by score, new launches and price history
- Scoring and risk calculation per token
- Discovery lists: trending, moonshots, safe, fastest growing, search and tags
- Read-only users, watchlists and alerts
- Generated CoinMarketCap links for tokens
- Scheduled jobs for snapshots, archiving and cleanup
- Swagger docs at `/docs`

## Not built yet

- Real market data from DEX APIs
- Sign-in and access control
- Redis caching (Redis is in Docker Compose, but the code doesn't use it)
- Push notifications
- Tests

## Quick start

You need Node.js 20+ and Docker.

```bash
git clone https://github.com/prateeekphukar/meme-coin-backend.git
cd meme-coin-backend
cp .env.example .env

docker compose up -d postgres     # database only
npm ci
npm run prisma:generate
npx prisma db push                # create the tables
npm run start:dev
```

Then open <http://localhost:3000/docs>. The database starts empty.

## Endpoints

Every path starts with `/api/v1`.

| Method | Path | What it returns |
|---|---|---|
| GET | `/tokens` | All tokens |
| GET | `/tokens/top` | Top tokens by score |
| GET | `/tokens/new-launches` | Recently launched tokens (`maxDays`, `minVolume`, `limit`) |
| GET | `/tokens/:id` | One token |
| GET | `/tokens/:id/price-history` | Price snapshots (`days`) |
| POST | `/tokens/sync-coinbase-urls` | Fills in CoinMarketCap links |
| GET | `/discovery/trending`, `/moonshots`, `/safe`, `/fastest-growing` | Discovery lists (all under `/discovery`) |
| GET | `/discovery/search/:query`, `/discovery/tags/:tags` | Search by text or tag |
| GET | `/scoring/calculate/:tokenId`, `/scoring/risk/:tokenId` | Score or risk for one token |
| POST | `/scoring/calculate-all` | Recalculates every score |
| GET | `/users`, `/users/:id` | Users |
| GET | `/watchlists/user/:userId` | A user's watchlists |
| GET | `/alerts` | Alerts |

## More docs

- [New launches endpoint](NEW_LAUNCHES_FEATURE.md)
- [CoinMarketCap links](COINBASE_URLS.md)
- [Frontend example](examples/frontend-integration.html)

Some of these describe planned features as if they were finished. This README is the accurate one.

## License

[MIT](LICENSE)
