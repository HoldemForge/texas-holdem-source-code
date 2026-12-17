<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/logo-dark-bg.svg">
    <img src="assets/logo-light-bg.svg" alt="HoldemForge" width="460">
  </picture>
</p>

<h1 align="center">Texas Hold'em Source Code — Self-Hosted Poker Club Platform</h1>

<p align="center">
  Multiplayer poker tables · private clubs · admin panels · one-command Docker deployment<br>
  Entertainment play only — no deposits, no withdrawals, no cash-out
</p>

<p align="center">
  <a href="#contact"><b>Contact us</b></a> ·
  <a href="https://holdemforge.com/">Website</a> ·
  <a href="#whats-included">What's included</a> ·
  <a href="https://github.com/holdemforge/holdem-core">Open-source toolkit</a> ·
  <a href="https://github.com/HoldemForge/texas-holdem-source-code-zh">中文</a> ·
  <a href="https://github.com/HoldemForge/texas-holdem-source-code-zh/blob/main/README.zh-Hant.md">繁體</a>
</p>

<p align="center">
  <img src="assets/table-all-in.gif" alt="Texas Hold'em source code in action: nine-player table, one player all in with two callers, the board runs out and the winner takes the pot" width="260">
</p>

<p align="center">
  🎮 Want to try it first? <a href="#contact"><b>Contact us</b></a> for a personal demo account and play on a live server.
</p>

---

## What it is

HoldemForge is the complete **Texas Hold'em source code** for a ready-to-deploy **poker club platform**. Players create clubs, invite friends and open tables; operators manage players, clubs and content from the owner panel. You get the full source code and deploy it on your own server with one script.

This repository is the English overview; the full source code is delivered on purchase. Try the free [poker odds calculator](https://holdemforge.com/poker-odds-calculator/) and [starting hand chart](https://holdemforge.com/poker-starting-hand-chart/), built on our open-source engine.

> **Entertainment only.** There is no wallet, deposit, withdrawal or cash-out anywhere in the system. Chips are scores on the table.

## Who it's for

| You are | You can use it to |
|---|---|
| A community or friend group running poker nights | Launch your own branded club app on your own server |
| A casual / social game studio | Start from a working multiplayer base and build your own features |
| A development agency | Rebrand it and deliver it to your clients |
| A developer learning real-time multiplayer | Study a complete Cocos Creator + Node.js + WebSocket game |

## Features

**Three games** — Texas Hold'em, [Short Deck (36 cards) and Omaha (four hole cards)](https://holdemforge.com/short-deck-omaha-source-code/). Each table chooses No-Limit or Pot-Limit, seats 2 to 9 players and sets its own blinds and buy-in range.

**Clubs** — create a club or join one by its ID; appoint admins and manage members; set the club name, avatar and announcement; only authorised members can open tables.

**Tables** — straddle; buy-ins approved by the club owner; time bank; spectating; table chat; rabbit hunting; Run It Twice; top-ups between hands; same-IP check when taking a seat; automatic reconnect after a dropped connection or when the app returns from the background.

**Players** — sign up by phone (international codes supported) or email with a verification code; password reset; profile, avatar and signature; hand history and career stats; notifications and a message centre.

**Operators** — owner panel (players, clubs, ads, website content, SMS / email providers, sign-up switches); admin panel scoped to assigned clubs; two marketing websites.

**Five languages** — English, Simplified Chinese, Traditional Chinese, Japanese, Korean.

**Custom development** — game modes, features and the interface can be extended to your requirements, beyond what's listed here.

## Screenshots

<p>
  <img src="assets/screenshots/sign-in.jpg" alt="Texas Hold'em poker app sign-in screen with phone and email options" width="200">
  <img src="assets/screenshots/news.jpg" alt="Poker club platform home screen with messages and news" width="200">
  <img src="assets/screenshots/clubs.jpg" alt="My poker clubs: three private clubs, each with a live table" width="200">
  <img src="assets/screenshots/facing-raise.jpg" alt="Nine-player Texas Hold'em table, facing a raise with pot-fraction bet buttons" width="200">
</p>

**Poker app sign-in** · **Home and news** · **My poker clubs** · **Nine-player Texas Hold'em table (facing a raise)**

<p>
  <img src="assets/screenshots/omaha.jpg" alt="Omaha six-player table with four hole cards and pot-fraction bet buttons" width="200">
  <img src="assets/screenshots/short-deck.jpg" alt="Short Deck six-player table at showdown, with 6+ and the ante on the felt" width="200">
</p>

**Omaha table** · **Short Deck showdown**

## Built with

| Part | Technology |
|---|---|
| Player client | Cocos Creator + TypeScript (web / H5) |
| Game server | Node.js, real-time WebSocket |
| Admin panels, websites | Node.js |
| Data | MySQL, Redis |
| Deployment | Docker Compose — 8 containers, only the gateway is exposed |

```mermaid
flowchart LR
    P["Players<br/>(browser / mobile web)"] -->|HTTPS| G["Gateway<br/>the only public entry, serves the player client"]
    OP["Operators"] -->|HTTPS| G
    G -->|WebSocket| S["Game server<br/>Node.js"]
    G --> M["Owner panel"]
    G --> A["Admin panel"]
    G --> W["Two websites"]
    S --> DB[("MySQL")]
    S --> R[("Redis")]
    M --> DB
    M --> R
    A --> R
```

## Deployment

- **One script.** `install.sh` generates every secret on first run, can obtain HTTPS certificates automatically and checks the installation at the end. Re-running it only rebuilds what changed.
- **No third-party keys in the code.** SMS and email providers are configured in the owner panel after deployment.
- **Change domains without rebuilding the client.** Server addresses are set at deploy time.
- **Rebrand in one place.** One setting for the platform name; images are replaced by name from a checklist.
- **Requirements:** a Linux server and a domain name. Step-by-step instructions are in the included deployment guide.

## What's included

- Full source code: player client, game server, owner and admin panels, two websites
- One-command deployment package with empty database schema
- Deployment guide, rebranding checklist, open-source licence list
- A clean source snapshot — no test data, no third-party keys

Pricing, licensing and support: [get in touch](#contact).

## Open source

[**holdem-core**](https://github.com/holdemforge/holdem-core) — an open-source Texas Hold'em toolkit from HoldemForge for TypeScript: hand evaluation (~20 million hands per second, verified on all 133,784,560 seven-card hands), exact equity, side-pot settlement and unbiased shuffling. MIT licensed.

[**poker-starting-hand-equity**](https://github.com/HoldemForge/poker-starting-hand-equity) — the preflop all-in equity of every Hold'em and Short Deck starting hand at 2 to 9 players, accurate to ±0.05 percentage points, as CSV files and an npm package, with the script that reproduces it. MIT licensed.

## What this is not

- It contains no real-money features, and none are offered.
- We don't sell it for gambling, and we don't help anyone use it that way. Buyers are responsible for complying with the laws where they operate.

## About

HoldemForge is an independent studio that builds poker software — this platform, its deployment tooling and the open-source toolkit above.

## Contact

- Email: [hello@holdemforge.com](mailto:hello@holdemforge.com)
- Telegram: [@holdemforge](https://t.me/holdemforge)
- Website: [holdemforge.com](https://holdemforge.com)

We'll reply within 24 hours.

**Official contact only:** hello@holdemforge.com and Telegram @holdemforge. We never message you first — anyone else is not us.
