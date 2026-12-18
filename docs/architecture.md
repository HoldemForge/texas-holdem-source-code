# Poker source code system architecture: servers, real-time messaging, dealing and the chip ledger

**English** · [简体中文](https://github.com/HoldemForge/texas-holdem-source-code-zh/blob/main/docs/architecture.md) · [Back to the README](../README.md)

This page describes the technical architecture of the HoldemForge Texas Hold'em club platform: which services it runs, how the game client talks to the server, how a hand is played and how chips are accounted for. Everything here describes what the delivered source code does.

## Services

A deployment runs 8 Docker containers. Only the gateway is exposed:

| Container | Role |
|---|---|
| `gateway` (nginx) | The single entry point: routes each domain to its service and serves the web game client and media files |
| `game` | Game server (Node.js): lobby and table WebSockets, plus HTTP endpoints for sign-up and sign-in |
| `master` | Owner panel |
| `oa` | Admin panel |
| `www`, `www2` | The two marketing websites |
| `mysql` | MySQL 8: accounts, clubs, tables, hand histories and the chip ledger |
| `redis` | Redis 7: sign-in tokens, verification codes, caches and messages between the panels |

With automatic HTTPS turned on, a Caddy container is added to obtain and renew certificates.

```mermaid
flowchart LR
    P["Players<br/>(browser / mobile app)"] -->|HTTPS / WSS| G["Gateway (nginx)<br/>single entry point"]
    OP["Operators"] -->|HTTPS| G
    G -->|lobby WebSocket + HTTP| S["Game server"]
    G -->|table WebSocket| S
    G --> M["Owner panel"]
    G --> A["Admin panel"]
    G --> W["Two websites"]
    S --> DB[("MySQL")]
    S --> R[("Redis")]
    M --> DB
    M --> R
    M -->|signed Redis messages| A
```

**The gateway** routes seven domains: the game client, the game API, table connections, the owner panel, the admin panel and the two websites. Unknown domains are dropped, and internal endpoints (`/internal`) return 404 from outside.

## Real-time messaging

- The game client keeps two WebSocket connections to the game server: the **lobby connection** for sign-in, clubs, notifications and hand histories, and the **table connection** for joining tables, betting, chat and table updates.
- Messages are JSON (path, command, arguments), and the server only runs commands on its allowlist.
- Connections run over HTTPS / WSS, and the server checks where each connection comes from. Joining a table requires a token issued at sign-in (HMAC-signed); every message carries an increasing sequence number and a timestamp, and repeated or stale messages are ignored.
- Heartbeat: the client pings every 5 seconds and treats 30 seconds without any message as a dropped connection.

## Reconnecting

- **A dropped player keeps their seat.** The table shows them as offline; when it's their turn the clock runs as usual, and on timeout they check if they can, otherwise fold.
- **Back to the table automatically.** The client retries up to 10 times within 30 seconds, signs back in and returns to the same table. The server sends a full table snapshot (board, main and side pots, seats, whose turn it is) and the screen picks up where it left off.
- When a phone app comes back from the background, a reconnect that finishes within 3 seconds shows no prompt.
- Signing in on a new device disconnects the old one.

## How a hand runs

1. **Opening a table.** An authorised club member opens a table and chooses the game (Hold'em, Short Deck, Omaha), No-Limit or Pot-Limit, blinds, seats, duration, buy-in range and whether buy-ins need approval.
2. **Sitting down.** With buy-in approval on, a member's buy-in waits for the club owner or an admin; standing up before approval withdraws the request.
3. **Starting.** The club owner starts the first hand; after that, hands run back to back. Each hand moves the button and posts the blinds (with straddle on and four or more players, a straddle of two big blinds is added), then shuffles and deals.
4. **Betting rounds.** Preflop, flop, turn and river, with a clock on every action.
5. **Showdown and pots.** Main and side pots are built in layers from each player's contribution, each layer goes to its best hand, and ties split.
6. **Settlement.** The hand is written to the chip ledger (below) and the next hand begins. Chips added during a hand count from the next hand.
7. **Closing.** When the table's time is up it closes and produces a report card: each player's result = current chips − total buy-ins.

**Run It Twice** triggers when the table has the rule on, only two players remain and one of them is all in; the rest of the board is dealt twice.

## Shuffling and dealing

- Cards are shuffled with Fisher–Yates using Node.js's cryptographically secure `crypto.randomInt`, once at the start of every hand; when a hand is run twice, the remaining cards are shuffled again the same way.
- `Math.random` is not used anywhere in shuffling or dealing.

## The chip ledger

There is no wallet, deposit, withdrawal or cash-out anywhere in the system; chips are only scores on the table. The ledger's job is to make sure every chip adds up.

- **One transaction per change.** Buy-ins, top-ups, withdrawn buy-ins and every hand's settlement each run in one MySQL transaction that first locks the affected players' rows (`SELECT … FOR UPDATE`, in player-ID order so transactions never wait on each other), and retries automatically on a deadlock.
- **Never recorded twice.** Each player's entry for each hand has a unique ID (a unique database index), so submitting the same entry again records it only once.
- **Every hand sums to zero.** Settlement checks before and during the write that all players' net results add up to 0, and writes nothing if they don't.
- **If the database fails,** the table pauses and retries every 5 seconds with the same ID, then carries on automatically once the write succeeds: nothing is lost and nothing is counted twice.
- Report cards are kept in the same transaction as the ledger.

## Data

- **MySQL:** 21 tables for accounts, clubs, tables, hand histories and stats, the chip ledger and the back office. The delivery includes the empty schema only, with no data.
- **Redis:** sign-in tokens, verification codes and rate limits, caches, and messages between the panels. Live game state is held in the game server's memory.
- **Media:** avatars, banners and other images are stored in a local folder on the server and served by the gateway.

## The two back offices

- **Owner panel:** connects to MySQL and Redis directly and manages players, clubs, ads, website settings, SMS and email providers and sign-up switches. Account and club deletions and account creation go to the game server through internal endpoints protected by a key.
- **Admin panel:** has no direct database access and works from a local read-only copy. The owner panel pushes data to it over Redis; every message is HMAC-signed and valid for 5 minutes. Each admin sees only the clubs they manage.

## Deployment

One script, `install.sh`, installs everything: it generates every secret on first run, can obtain HTTPS certificates automatically and checks the installation at the end; re-running it only rebuilds what changed. There are three ways to go live: the bundled Caddy obtains certificates for you; join a reverse-proxy network already on the server; or publish the gateway on a local port for your own reverse proxy. You need a Linux server and a domain name. See [Project structure](project-structure.md) for what each folder contains.

## Built to be customised

Game modes, features and the interface can be extended to your requirements, beyond what's listed here.

---

Want to see it running first? [Contact us](../README.md#contact) for a private demo account.
