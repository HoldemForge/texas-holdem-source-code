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
  <a href="https://holdemforge.com/"><img src="https://img.shields.io/badge/website-holdemforge.com-C8963E?style=flat-square" alt="Website: holdemforge.com"></a>
  <a href="https://t.me/holdemforge"><img src="https://img.shields.io/badge/Telegram-@holdemforge-26A5E4?style=flat-square&logo=telegram&logoColor=white" alt="Telegram: @holdemforge"></a>
  <a href="#deployment"><img src="https://img.shields.io/badge/deploy-Docker,_one_command-2496ED?style=flat-square&logo=docker&logoColor=white" alt="Deployment: Docker, one command"></a>
  <a href="https://holdemforge.com/short-deck-omaha-source-code/"><img src="https://img.shields.io/badge/games-Hold%27em_%C2%B7_Short_Deck_%C2%B7_Omaha-2E7D32?style=flat-square" alt="Games: Hold'em, Short Deck and Omaha"></a>
  <a href="#built-with"><img src="https://img.shields.io/badge/stack-Cocos_Creator_%C2%B7_Node.js_%C2%B7_MySQL_%C2%B7_Redis-555555?style=flat-square" alt="Stack: Cocos Creator, Node.js, MySQL, Redis"></a>
  <a href="#what-this-is-not"><img src="https://img.shields.io/badge/play_money_only-no_cash--out-8B1E1E?style=flat-square" alt="Play money only, no cash-out"></a>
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
  ✅ Free demo account · ✅ Live code walkthrough before you buy · ✅ Pay in two parts: 40% + 60%<br>
  <a href="#contact"><b>Contact us</b></a> for a demo account · <a href="#how-buying-works">How buying works</a>
</p>

---

## What it is

HoldemForge is the complete **Texas Hold'em source code** for a ready-to-deploy **poker club platform**. Players create clubs, invite friends and open tables; operators manage players, clubs and content from the owner panel. You get the full source code and deploy it on your own server with one script.

This repository is the English overview; the full source code is delivered on purchase. Try the free [poker odds calculator](https://holdemforge.com/poker-odds-calculator/) and [starting hand chart](https://holdemforge.com/poker-starting-hand-chart/), built on our open-source engine.

> **Entertainment only.** There is no wallet, deposit, withdrawal or cash-out anywhere in the system. Chips are scores on the table.

## Key features

<table>
  <tr><th nowrap align="left" valign="top">Games</th><td>Texas Hold'em · <a href="https://holdemforge.com/short-deck-omaha-source-code/">Short Deck (36 cards) · Omaha (four hole cards)</a> · No-Limit or Pot-Limit · 2 to 9 players · blinds and buy-in range set per table</td></tr>
  <tr><th nowrap align="left" valign="top">Clubs</th><td>Create a club or join one by its ID · appoint admins and manage members · club name, avatar and announcement · only authorised members can open tables</td></tr>
  <tr><th nowrap align="left" valign="top">Tables</th><td>Straddle · buy-ins approved by the club owner · time bank · spectating · table chat · rabbit hunting · Run It Twice · top-ups between hands · same-IP check when taking a seat · automatic reconnect after a dropped connection or a return from the background</td></tr>
  <tr><th nowrap align="left" valign="top">Players</th><td>Sign-up by phone (international codes) or email with a verification code · password reset · profile, avatar and signature · hand history and career stats · notifications and a message centre</td></tr>
  <tr><th nowrap align="left" valign="top">Operators</th><td>Owner panel: players, clubs, ads, website content, SMS / email providers, sign-up switches · admin panel scoped to assigned clubs · two marketing websites</td></tr>
  <tr><th nowrap align="left" valign="top">Deployment</th><td><a href="#deployment">One-script Docker install</a> that generates every secret and can obtain HTTPS certificates · change domains without rebuilding the client · rebrand in one place · one Linux server and a domain name</td></tr>
  <tr><th nowrap align="left" valign="top">Languages</th><td>English · Simplified Chinese · Traditional Chinese · Japanese · Korean</td></tr>
  <tr><th nowrap align="left" valign="top">Custom development</th><td>Game modes, features and the interface can be extended to your requirements, beyond what's listed here</td></tr>
</table>

## Who it's for

| You are | You can use it to |
|---|---|
| A community or friend group running poker nights | Launch your own branded club app on your own server |
| A casual / social game studio | Start from a working multiplayer base and build your own features |
| A development agency | Rebrand it and deliver it to your clients |
| A developer learning real-time multiplayer | Study a complete Cocos Creator + Node.js + WebSocket game |

## Screenshots

In the order you'd use it: sign in → set up a club → open a table → play → review your stats.

<table>
  <tr>
    <td align="center" valign="top"><img src="assets/screenshots/sign-in.jpg" alt="Texas Hold'em poker app sign-in screen with phone and email options" width="200"><br><b>1 · Sign in</b><br>Phone or email</td>
    <td align="center" valign="top"><img src="assets/screenshots/news.jpg" alt="Poker club platform home screen with messages and news" width="200"><br><b>2 · Inbox</b><br>Messages and news</td>
    <td align="center" valign="top"><img src="assets/gifs/create-club.gif" alt="Creating a poker club: type the club name and motto, then open the new club" width="200"><br><b>3 · Create a club</b><br>Set a name and motto</td>
  </tr>
  <tr>
    <td align="center" valign="top"><img src="assets/screenshots/clubs.jpg" alt="My poker clubs: three private clubs, each with a live table" width="200"><br><b>4 · My clubs</b><br>Live tables at a glance</td>
    <td align="center" valign="top"><img src="assets/gifs/open-table.gif" alt="Opening a table: set the blinds to 10/20, nine seats and two hours with buy-in approval on, then sit at the new table" width="200"><br><b>5 · Open a table</b><br>Blinds, seats and duration</td>
    <td align="center" valign="top"><img src="assets/gifs/approve-buy-in.gif" alt="The club owner approves a player's buy-in request from the table" width="200"><br><b>6 · Approve buy-ins</b><br>Right from the table</td>
  </tr>
  <tr>
    <td align="center" valign="top"><img src="assets/screenshots/facing-raise.jpg" alt="Nine-player Texas Hold'em table, facing a raise with pot-fraction bet buttons" width="200"><br><b>7 · Nine-max Texas Hold'em</b><br>Pot-fraction bet buttons</td>
    <td align="center" valign="top"><img src="assets/screenshots/omaha.jpg" alt="Omaha six-player table with four hole cards and pot-fraction bet buttons" width="200"><br><b>8 · Omaha</b><br>Four hole cards, Pot-Limit</td>
    <td align="center" valign="top"><img src="assets/screenshots/short-deck.jpg" alt="Short Deck six-player table at showdown, with 6+ and the ante on the felt" width="200"><br><b>9 · Short Deck</b><br>36 cards, with antes</td>
  </tr>
  <tr>
    <td colspan="3" align="center" valign="top"><img src="assets/screenshots/stats.jpg" alt="Poker stats screen: hands played, VPIP, preflop raise, showdown and all-in win rates, and recent games" width="200"><br><b>10 · Stats</b><br>Career stats and every game</td>
  </tr>
</table>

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

More technical detail: [System architecture](docs/architecture.md) (services, real-time messaging, how a hand runs, the chip ledger) · [Project structure](docs/project-structure.md)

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

## How buying works

1. **Try the demo.** Ask us for a demo account and play on our test server from your phone. Free.
2. **See the code.** A live screen-share: we walk you through the source and install it from scratch while you watch.
3. **Pay 40%.** You receive the game client source (Cocos Creator project) and the deployment guide.
4. **Pay 60%.** You receive the server, admin panels, websites and one-click deployment package. Support starts.

Payment is in USDT on TRC-20, paid directly to us in two parts: 40% for the game client source, then the remaining 60% once you're satisfied. Prices and what each licence includes are on our website: [pricing and how buying works](https://holdemforge.com/#pricing).

## Questions

**Can I see a demo first?**
Yes. Contact us for a demo account on our test server and play from your phone's browser. To see the code, book a live screen-share.

**Do players need to download an app?**
No. Players open the site in a phone or desktop browser. The same source can also be built into native Android and iOS apps, by you or by us.

**Can I modify the code after I buy it?**
Yes. You get the complete project source, not a compiled package. It uses common technology — TypeScript, Node.js, MySQL, Redis and Docker — so finding a developer to work on it is not hard, and you can also develop it yourself with AI coding tools.

**Can you customise it for us?**
Yes. Game modes, features and the interface can be extended to your requirements, beyond what the system does today. Send us what you have in mind and we'll quote.

**How much does it cost?**
Prices and what each licence includes are on our website: [pricing and how buying works](https://holdemforge.com/#pricing).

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
