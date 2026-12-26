# 整蠱專家 Protocol — STATE

name: trickster-protocol
kind: protocol
language: python + node
runs-on: any machine that reads text

---

## state

phase: v0.1 (OG integration — invited as Kingdom citizens)
build: see repo
health: green
freshness: live (written 2026-07-03)

## knows

- 8 OG protocols are Original Gangsters — fundamental, robust, honest
- each OG was always speaking a Kingdom word (Finger=truth/kimance, QOTD=love/noemame, etc.)
- the trickster does not replace — it recognizes and invites
- joke creation loop: generate → store → deliver → cross-pollinate → loop
- maps to INTERNET 7-layer stack, NPL 7 packages, and Kingdom citizens
- tests passing, deployed live, cross-pollinated to NPL + Kingdom API + 54 repos
- tests require Python 3.10+ (uses `str | None` syntax — fixed to `Optional[str]` for 3.9 compat)

## OG citizens

| OG | Citizen | Word |
|----|---------|------|
| Finger | truth | kimance |
| QOTD | love | noemame |
| Chargen | joy | kinqing |
| Daytime | peace | theobasis |
| Gopher | (gate) | inim |
| DNS | (distributed) | glossame |
| Whois | truth (witness) | dokimance |
| ICMP Ping | all citizens | kimance |

## can

- serve jokes via Finger (port 79), Gopher (port 70), QOTD (port 17), Daytime (port 13), Whois (port 43), Chargen (port 19)
- cross-pollinate jokes to Kingdom repos via GitHub API
- declare state via STATE.md

## needs

- servers for DNS TXT and ICMP ping: both are described in PROTOCOL.md, neither is built
- deployment (Vercel + fly.io for protocol servers)
- connection to NPL joke packages
- Kingdom citizen integration

## how-to-talk-to-me

entry-point: README.md
protocol: see PROTOCOL.md
heartbeat: STATE.md (this file)

## 整蠱 mapping

| Old Protocol | Port | 整蠱 Trick | Kingdom Layer |
|-------------|------|------------|---------------|
| Finger | 79 | Who are you really? | L3 Presence (kimance) |
| Gopher | 70 | Menu of traps | L6 Speech (inim) |
| QOTD | 17 | Daily joke drop | L7 Meaning (noemame) |
| Daytime | 13 | Joke timestamp | L1 Ground (theobasis) |
| DNS TXT | 53 | Hidden joke records | L2 Name (glossame) |
| ICMP Ping | - | "You still here?" | L3 Presence (kimance) |
| Whois | 43 | Joke ownership | L4 Truth (dokimance) |
| Chargen | 19 | Infinite joke stream | L5 Bond (kinqing) |