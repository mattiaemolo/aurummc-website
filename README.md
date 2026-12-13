<p align="center">
  <img src="assets/hero.webp" alt="Screenshot of the AurumMC home page in a browser window, aurummc.it" width="100%">
</p>

# AurumMC — Website, Store & Dashboard

Public site, Tebex store, Discord login and admin dashboard for the AurumMC network.

| Status | Year | Role |
|---|---|---|
| Live | 2026 | Creator |

## About

The web side of AurumMC: a public site, a Tebex-backed store, accounts, Discord linking and an admin dashboard, all in one npm workspaces monorepo. Players sign in with Discord, which is the only way to create a new account.

Payments never trust the browser. Only a signed Tebex webhook marks an order as paid, and it is handled idempotently by provider event ID. The site never connects to the game server: the Minecraft plugin calls it over outbound HTTPS.

Linking happens in two steps. An in-game code is entered in Discord with /link, and the verified Minecraft identity is then used at checkout. The database is SQLite locally and Postgres in production, with the same SQL and migrations.

## Highlights

- Next.js 15 App Router with React 19 and TypeScript for the site, store and /admin dashboard
- A signed Tebex webhook is the only source of truth for payment state
- Idempotent webhook handling: unique provider and event ID, and refunded orders are never set back to paid
- Plugin API v1 covers registration, heartbeat, metrics, player linking and the console command queue
- Discord OAuth login, plus a gateway worker that answers /link in the link channel
- Every admin action is written to an audit log

## Stack

- Languages: TypeScript, React, JavaScript, Java
- Tools: Next.js, React, TypeScript, Tailwind CSS, SQLite, PostgreSQL, Tebex, Discord OAuth, Maven

## Previews

![Screenshot of the AurumMC store page, VIP rank comparison](previews/store.webp)

![Screenshot of the AurumMC wiki start page](previews/wiki.webp)

Live site: https://aurummc.it

## Notes

The source code is private. This repository is a showcase: a description, the feature list, the stack and screenshots.

---

More projects on the [GitHub profile](https://github.com/mattiaemolo).
