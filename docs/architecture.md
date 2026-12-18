# Poker source code system architecture: services, dealing and the chip ledger

**English** · [简体中文](https://github.com/HoldemForge/texas-holdem-source-code-zh/blob/main/docs/architecture.md) · [Back to the README](../README.md)

This page describes the technical architecture of the HoldemForge Texas Hold'em club platform. Everything here describes what the delivered source code does.

## Services

A deployment runs 8 Docker containers, and only the gateway is exposed.

| Container | Role |
|---|---|
| `gateway` (nginx) | The single entry point; also serves the web game client and media files |
| `game` | Game server (Node.js), with real-time lobby and table WebSockets |
| `master`, `oa` | Owner panel and admin panel |
| `www`, `www2` | The two marketing websites |
| `mysql`, `redis` | Data storage and cache |

```mermaid
flowchart LR
    P["Players<br/>(browser / mobile app)"] -->|HTTPS / WSS| G["Gateway"]
    OP["Operators"] -->|HTTPS| G
    G --> S["Game server"]
    G --> M["Owner panel"]
    G --> A["Admin panel"]
    G --> W["Two websites"]
    S --> DB[("MySQL")]
    S --> R[("Redis")]
    M --> DB
    M -->|pushes data| A
```

## How a hand runs

1. An authorised club member opens a table, chooses the game (Hold'em, Short Deck, Omaha) and No-Limit or Pot-Limit, and sets the blinds, seats, duration and buy-in range.
2. Players sit down and buy in; with buy-in approval on, the club owner or an admin approves each buy-in.
3. The club owner starts the first hand, and hands then run back to back: the button moves, blinds are posted (straddle optional), and the cards are shuffled and dealt.
4. Four betting rounds — preflop, flop, turn and river — with a clock on every action.
5. At showdown, main and side pots are built from each player's contribution and ties split; the hand is written to the chip ledger and the next one begins.
6. When the table's time is up it closes and produces a report card.

Run It Twice is supported: when only two players remain and one is all in, the rest of the board is dealt twice.

## Shuffling

Cards are shuffled with Fisher–Yates using a cryptographically secure random number generator (Node.js `crypto.randomInt`), once per hand. `Math.random` is never used.

## The chip ledger

There is no wallet, deposit, withdrawal or cash-out anywhere in the system; chips are only scores on the table.

- **One transaction per change:** buy-ins, top-ups and every hand's settlement each run in one MySQL transaction with the affected rows locked.
- **Never recorded twice:** every ledger entry has a unique ID, so a repeated submission is recorded only once.
- **Every hand sums to zero:** before a hand is written, the players' net results must add up to 0, or nothing is written.
- **If the database fails,** the table pauses, then writes the hand and carries on once the database is back: nothing is lost and nothing is counted twice.

## Reconnecting

A dropped player keeps their seat and their clock runs as usual. The client reconnects automatically within 30 seconds, returns to the same table and restores it to its current state.

## Deployment

One script, `install.sh`, installs everything: it generates every secret, can obtain HTTPS certificates automatically and checks the installation at the end. You need a Linux server and a domain name. See [Project structure](project-structure.md) for what each folder contains.

## Built to be customised

Game modes, features and the interface can be extended to your requirements.

---

Want to see it running first? [Contact us](../README.md#contact) for a private demo account.
