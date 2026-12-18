# Poker source code project structure: game client, game server, admin panels and deployment package

**English** · [简体中文](https://github.com/HoldemForge/texas-holdem-source-code-zh/blob/main/docs/project-structure.md) · [Back to the README](../README.md)

HoldemForge is the complete source code for a ready-to-deploy Texas Hold'em club platform. This page shows how the delivered source is organised: what each folder is and what it's written in. The full source code is delivered on purchase; only the structure is shown here.

## Overview

```text
holdemforge-source/
├── README.md, README.en.md     Overview in Chinese and English: components, licences, quick start
├── deploy/
│   ├── DEPLOYMENT-GUIDE.en.md, 部署指南.md
│   ├── build-web.sh            Builds the web game client
│   ├── web-mobile.build.json   Web build settings
│   └── oneclick/               One-click deployment package
├── new-ready-to-build/         Game client: Cocos Creator 3.8 + TypeScript
├── poker_server/game/          Game server: Node.js
├── project-master/             Owner panel: Node.js
├── project-oa/                 Admin panel: Node.js
├── introduce_server/           Marketing website (1)
└── new_introduce_server/       Marketing website (2)
```

## Game client `new-ready-to-build/`

A Cocos Creator 3.8.7 project with the game logic in TypeScript. It builds to a web (HTML5) client that players open in any phone or desktop browser; the same project can also be packaged as Android and iOS apps.

| Folder | Contents |
|---|---|
| `assets/script/` | Game logic, 75 TypeScript files, organised by screen: `login` (sign-in and sign-up), `GameLobby`, `GameClub`, `GameRoom` (table list), `GameTable`, `GameCareer` (stats), `GamePersonal` (profile), `common` (networking and shared components) |
| `assets/bundle/` | UI prefabs, images, sounds and animations |
| `assets/resources/` | Start-up config, loading screen and the five language packs (English, Simplified Chinese, Traditional Chinese, Japanese, Korean) |
| `extensions/` | The Oops framework plugins the project uses (MIT licence, kept with the delivery) |
| `build-templates/` | Web template. Server addresses are written to `runtime-config.js` at deploy time, so changing domains doesn't need a rebuild |
| `native/` | Android and iOS native project settings |

## Game server `poker_server/game/`

A real-time poker server in Node.js. Every hand runs on the server; the client only displays the game and sends the player's actions.

| Folder / file | Contents |
|---|---|
| `app.js` | HTTP API (sign-up, sign-in, verification codes) and the main WebSocket |
| `room_ws.js` | Table WebSocket |
| `common/dezhoupoker/` | The poker engine: `PokerGame.js` runs each hand (shuffle and deal, betting rounds, showdown and pots, settlement); the rules for the three games are in `DZGameLogic.js`, `VariantLogic.js` and `variants.js`; `core/` and `managers/` are modular betting, pot and state calculations, checked against the main flow on every hand; `security/` holds the secure random numbers |
| `common/dezhoupoker/tests/` | Unit tests: 10 files, about 265 cases, covering betting, dealing, pots, timers, state, secure random numbers and more |
| `common/money/` | The chip ledger: every chip movement happens in one MySQL transaction with the affected rows locked, and the same entry is never recorded twice |
| `common/class/` | Clubs, rooms and other business objects |
| `common/logic/`, `common/http/` | User, room and chat logic, and the HTTP endpoints |
| `common/services/` | Room expiry, file storage, SMS and email provider integrations and other services |
| `Dockerfile` | Container image |

## Owner panel `project-master/`

The operator's back office: players, clubs, ads, website content, SMS and email providers, and sign-up switches. `routes/` holds the API, `public/` the panel's pages.

## Admin panel `project-oa/`

The back office for club admins. Access is granted per club, so each admin sees only the clubs they manage.

## Two marketing websites `introduce_server/`, `new_introduce_server/`

Two websites in different styles; use either or both. Their basic settings go in a config file at deploy time; the settings for `introduce_server` can also be changed in the owner panel.

## One-click deployment package `deploy/oneclick/`

| File | Contents |
|---|---|
| `install.sh` | One-script install: generates every secret on first run, can obtain HTTPS certificates automatically and checks the installation at the end. Re-running it only rebuilds what changed |
| `docker-compose.yml` | Container setup for every service; only the gateway is exposed |
| `compose.https.yml`, `compose.edge.yml`, `compose.port.yml` | Three ways to go live: a bundled Caddy that obtains and renews HTTPS certificates; joining a reverse-proxy network already on the server; or publishing the gateway on a local port for your own reverse proxy |
| `gateway/` | Gateway config: routes each domain to the game client, game server, both panels and the websites |
| `mysql/` | An empty database schema with no data |
| `media-seed/` | Default inbox banners and panel logo; replace them with files of the same name |
| `site.env.example`, `site.env.example.zh-CN` | Site settings template (English, Chinese) |
| `update-web.sh` | Updates the web game client |

## Not in the package

- Test data or any real user data.
- Third-party keys: SMS and email providers are entered in the owner panel after deployment.
- Version-control history.

## Built to be customised

Game modes, features and the interface can be extended to your requirements, beyond what's listed here.

---

Want to see it running first? [Contact us](../README.md#contact) for a private demo account. See also: [System architecture](architecture.md).
