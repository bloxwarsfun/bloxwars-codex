# BLOXWARS — Threat Model & Security Policy

Scope: the BLOXWARS game client, the authoritative War Server, the managed
database, and the $BWARS tournament/tier surface on Solana. This document uses
**STRIDE** and traces data across trust boundaries, with attention to the abuse
patterns specific to a free-to-play Web3 game that gates real value.

---

## 1. Assets & Trust Boundaries

| Asset | Why it matters |
|---|---|
| Medals ledger | Soft currency gating nation/cosmetic unlocks. Must not be forgeable. |
| War results | Drive Medal awards, streaks, leaderboard rank. |
| Tournament pots | Real $BWARS held in escrow per tournament. Highest-value target. |
| Prestige tier reads | Determine badges, seeding, and votes. |
| Account identity | Anonymous localStorage secret mapping to server account. |

**Trust boundaries:**

```
[ Browser Client ]  --WSS/REST-->  [ War Server ]  --SQL-->  [ Postgres ]
   (UNTRUSTED)                       (AUTHORITY)              (private net)
        |                                |
        | wallet read                    | RPC verify
        v                                v
              [ Solana Mainnet — read-only gating ]
```

**Core principle:** the client is never trusted. Every value-bearing decision (Medals, war outcome, pot settlement) is made on the War Server. The client only displays.

---

## 2. STRIDE Analysis

### Spoofing

| Threat | Vector | Mitigation |
|---|---|---|
| Impersonate another account | Steal/guess the localStorage identity secret | High-entropy server-issued secrets; bind sensitive actions to the active socket session; rotate on suspicious activity. |
| Fake wallet ownership for tier/entry | Claim a wallet the user does not control | Require a signed message (wallet `signMessage`) to link a wallet; never grant tier from a self-reported address. |
| Spoof the War Server to the client | MITM the WSS relay | Enforce WSS/TLS only; pin the relay origin; reject mixed-content. |

### Tampering

| Threat | Vector | Mitigation |
|---|---|---|
| Mint Medals by editing client state | Modify localStorage / memory | Medals are server-owned. The client cannot write the ledger. Editing local state changes display only. |
| Forge a war result | Craft a `POST /api/war-result` payload | Server validates result against relayed war events (min duration, plausible event sequence) before awarding. Reject results with no matching authoritative war session. |
| Manipulate tournament outcome | Submit a fabricated winner | Winner is determined by the authoritative duel session on the server, not by client claim. |

### Repudiation

| Threat | Vector | Mitigation |
|---|---|---|
| Deny entering / disputing a payout | Player claims they never joined or won | Append-only audit of tournament entries, settlement, and rake to `bloxwars_tournaments`; immutable per-tournament record with entrant list, winner, and pot. |
| Treasury dispute | Community questions buyback/burn | Treasury is a public wallet; burns and buybacks are on-chain and independently verifiable. |

### Information Disclosure

| Threat | Vector | Mitigation |
|---|---|---|
| Leak account/wallet linkage | Over-broad API responses | Return only the requesting account's data; never enumerate accounts; scope every read to the session identity. |
| Expose infra provider | Verbose errors / headers | Generic error envelopes; the real infrastructure provider is never disclosed publicly. |
| DB exposure | Direct DB reachability | Postgres on a private network, reachable only by the War Server. No client path to the DB. |

### Denial of Service

| Threat | Vector | Mitigation |
|---|---|---|
| Flood the war relay | Mass socket connections / message spam | Per-IP and per-account connection caps; message rate limits; drop malformed frames early. |
| Tournament griefing | Join-and-leave to disrupt brackets | Entry locks $BWARS up front; rage-quit forfeits the duel, not the bracket; `<2 players → cancel + refund` is automatic. |
| Medal-faucet abuse | Automated win farming | Daily Medal cap (~300) enforced server-side; win-streak and first-win bonuses reward real play, not volume. |

### Elevation of Privilege

| Threat | Vector | Mitigation |
|---|---|---|
| Buy combat advantage | Expect pay-to-win | By design impossible: $BWARS never buys HP, damage, or cooldown. Tier grants are cosmetic/access only and enforced server-side. |
| IDOR on another account's cosmetics/Medals | Swap an id in an API call | Every read/write verifies the resource belongs to the session identity, even for privileged service operations. Never trust a client-supplied account id. |
| Vote-weight abuse | Inflate GENERAL-tier influence | Tier is read live from on-chain balance at vote time; no cached/forgeable tier flag. |

---

## 3. Web3-Game-Specific Abuse Patterns

- **Bot farming.** Neutralized economically: Medals have no dollar value and a daily cap, so farming yields nothing sellable. $BWARS is never minted from play, so there is no farm-and-dump output.
- **Collusion / match-throwing in duels.** Server validates a minimum duration and rejects instant-win spam; suspicious win-trading patterns are flagged for review before settlement.
- **Sybil for prestige votes.** Tier and votes are gated by real on-chain holdings read at action time, raising the cost of sock-puppetry to the cost of supply.
- **Refund abuse.** The `<2 players` auto-refund is deterministic and idempotent; settlement is single-writer per tournament id to prevent double-payout or double-refund.
- **Wallet-drain phishing off-platform.** The game never asks for a seed phrase or a token approval beyond entry escrow; all official links are pinned (see Scam Warning in the umbrella README).

---

## 4. Settlement Integrity (highest-value path)

The tournament pot is the most attractive target. Controls:

1. **Single-writer settlement** per `tournament.id` — concurrent settle attempts are serialized; the first valid settlement wins, the rest are no-ops.
2. **Escrow-then-resolve** — entries are locked before the duel runs; the winner is resolved from the authoritative session; payout = pot − rake.
3. **Idempotent payout** — a settlement is recorded with a terminal `status`; replays cannot pay twice.
4. **Auditable rake** — rake is recorded per tournament; the buyback/burn portion is on-chain and verifiable.

---

## 5. Residual Risk & Posture

- **Client-side cheating of *display*** is possible and harmless: a player can make their own screen lie, but cannot change server-held Medals, results, or pots.
- **RPC dependency.** Tier/entry reads depend on Solana RPC availability; use redundant endpoints and fail closed (deny entry) on read failure rather than granting unverified access.
- **Social-engineering** remains the dominant real-world risk; mitigated by pinned official channels and never DMing users first.

**Disclosure:** report security issues privately via the official channels listed in the umbrella README. Do not run intrusive tests against production without written authorization.
