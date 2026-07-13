# VOID LEDGER

**A real-time situational-awareness console for nullsec operations in EVE Online.**

🔗 **Live:** [thevoidofneweden.com](https://thevoidofneweden.com) · Built as a single-file web app + serverless backend.

<!-- Optional: drop a screenshot or short GIF here -->
<!-- ![VOID LEDGER — threat board and region map](docs/screenshot.png) -->

---

## About

VOID LEDGER is a browser-based intelligence tool I built to keep myself alive while earning ISK in the most dangerous space in EVE Online. It ingests the raw, messy intel that players share in chat, cross-references it against a live PvP killboard and the game's official API, and turns it into a single glanceable console: who's near me, what they're flying, how dangerous they are, which way they're heading, and where the fighting is happening right now.

### What is EVE Online?

EVE Online is a massively multiplayer game launched by CCP Games in 2003 and still running more than two decades later. A few things make it unusual, and they're the reason a tool like this exists:

- **One universe, one server.** Nearly every player in the world shares a single persistent galaxy of ~7,800 star systems. There are no instances or shards — when two players meet, they are genuinely in the same place at the same time.
- **A real player-driven economy and politics.** Ships, modules, and ammunition are almost entirely built and traded by players. Territory ("sovereignty") is conquered and held by player alliances and coalitions. EVE's economy is complex enough that CCP has historically employed economists to study it, and its largest battles have destroyed the equivalent of tens of thousands of real-world dollars in a single fight.
- **Loss is permanent.** When a ship is destroyed, it and everything fitted to it are *gone*. This makes every engagement consequential and information genuinely valuable.

### The problem this solves

I operate in **nullsec** — lawless, player-controlled space where the rewards are high and there is no safety net. My activity is **ratting**: hunting NPC pirates for ISK. It's profitable, but it makes me a stationary, distracted, expensive target for roaming hostile players who hunt ratters for exactly that reason.

Staying alive means constantly reading several streams of information at once:

- **Intel channels** — free-text chat where allies call out hostile movements ("3 reds in EC- heading your way").
- **Local** — the list of every pilot currently in a system.
- **Directional scan (d-scan)** — a snapshot of the ships on grid around you.
- **Killboards** — third-party sites that log every PvP kill in the game.

In-game, these are scattered across windows and require a lot of manual pattern-matching under time pressure. **VOID LEDGER unifies them into one console** and does the pattern-matching automatically — parsing the chatter, resolving pilots to their kill history, flagging the shape and direction of incoming gangs, and routing me to (or away from) danger.

---

## Technologies Used

| Area | Stack |
| --- | --- |
| **Frontend** | Vanilla JavaScript (no framework), HTML, CSS — single-file architecture |
| **Graphics** | Hand-authored SVG for the region maps, animated event markers, and EVE ship-class brackets; CSS/SVG animation |
| **Audio** | Web Audio API for tiered, synthesized threat and kill alerts |
| **Backend** | Cloudflare Workers (serverless edge proxy) |
| **Hosting** | Cloudflare Pages on a custom domain |
| **Game API** | EVE ESI (official REST API) — OAuth 2.0 **SSO with PKCE**, character location, in-game autopilot waypoints, name/ID resolution |
| **External data** | zKillboard API (PvP killmails), dscan.info (fleet composition) |
| **Persistence** | Browser `localStorage` (no server-side accounts) |
| **Type/UI** | Space Grotesk, Chakra Petch, JetBrains Mono; a custom "Obsidian Gold" black-and-gold design system |

**A note on the architecture choice:** the entire client is a single self-contained HTML file. That's a deliberate constraint — it makes the tool trivially portable, versionable, and deployable, with no build step. The only server-side component is a small Cloudflare Worker whose sole job is to proxy APIs that a browser can't reach directly (zKillboard requires a real `User-Agent`; ESI killmail/name lookups are batched server-side to keep the client fast).

---

## Features

**Live intel parsing**
- Reads raw intel-channel text — including EVE's in-game `<url=showinfo:…>` markup — and extracts systems, pilots, and ship counts that plain parsing would miss.
- A live **local diff**: "+3 arrived · 2 left since 3:41" — the actual delta that signals a spike.

**Threat assessment**
- A **threat board** that ranks every reported pilot by killboard history, with the system and reported ship kept alongside.
- **Gang-shape verdicts** — reads the roles in a reported fleet (tackle, logi, DPS, capitals) and calls it: *TACKLE-HEAVY ROAM*, *CAPITALS ON FIELD*, *LONE HUNTER*, *RATTERS*, etc.
- **Direction and ETA** — inbound/outbound inference from the intel trail.

**Standings**
- A full **Winter Coalition** blue list (37 allied alliances) with per-alliance auto-expiry for alliances leaving the coalition on a known date.
- Blues are pulled out of all threat math so friendly chatter stops inflating the board; everyone else is treated as hostile.

**Maps**
- Region maps in the black-and-gold theme with per-event animations (contact pulse, spike throb, ESS ring), zoom-aware scaling, and fullscreen.
- **Ship-class brackets** — EVE's in-game hull-group icons (△ frigate, ⬠ cruiser, ◇ carrier…) recreated as inline SVG and mapped to every ship class the tool tracks.
- **Set an in-game destination straight from the map** — click a system (or search for one) to drop a real autopilot waypoint on your character via ESI.
- **Recent kills (7 days)** per system, pulled live from zKillboard.

**Live combat awareness**
- A **kill feed** that parses in-game kill reports and attributes each one by standing ("blue killed hostile" / "hostile killed blue").
- **Kill alerts** — a toast and a synthesized sound when a hostile kills a friendly near home.
- **ESS robbery tracking** with a live timer and the robbing gang's composition.

**Account integration**
- A **multi-character manager** using EVE SSO (PKCE) — add, switch, and sign out characters; the active character drives location and autopilot everywhere in the app.

---

## Process

I built VOID LEDGER the way I'd build a real product, iterating against my own daily use:

1. **Mockup-first.** For anything visual — the map, the kill feed, orbiting-pilot concepts, the ship-bracket set — I mocked the look in isolation first, got the feel right, then wired it into the live tool. This kept design decisions cheap to change.
2. **Real data, always.** Features were validated against actual coalition intel logs, real killmails, and live standings sheets — not toy inputs. That's how I caught, for example, that the parser was silently dropping real spikes because it wasn't handling EVE's chat markup.
3. **Feature-by-feature, driven by need.** Each addition came from an actual gap I hit while ratting: I kept missing the shape of incoming gangs, so I built the verdict system; friendly chatter kept inflating the board, so I built standings; I wanted to route without alt-tabbing, so I wired ESI waypoints.
4. **Verify, don't assume.** Because the tool talks to several external APIs and renders a lot of generated SVG, I leaned on automated checks — validating the app after every change and asserting rendered output programmatically rather than eyeballing it.

---

## What I Learned

- **OAuth 2.0 / PKCE end to end** — registering an application, implementing the PKCE authorization-code flow for a public client with no secret, handling exact-match redirect URIs (a `www` vs non-`www` mismatch cost me a debugging session), token refresh, and scoping.
- **Serverless edge functions** — using Cloudflare Workers to solve real browser limitations (CORS, required `User-Agent` headers, batching many API lookups server-side) rather than shipping a whole backend.
- **Parsing messy, real-world text** — EVE intel is free-form human chatter laced with game markup. Robust extraction meant designing around ambiguity, not assuming clean input.
- **SVG as a first-class UI layer** — building interactive, animated, zoomable maps and a full icon set by hand, and learning where SVG performance cliffs are.
- **Web Audio** — synthesizing distinct, tiered alert tones instead of shipping audio files.
- **Designing for split-second reading** — the whole point is glanceability under pressure, which shaped every color, layout, and information-hierarchy decision.
- **API integration discipline** — reading real API docs (ESI, zKillboard), respecting rate limits and caching, and degrading gracefully when a service is unavailable.

---

## Future Improvements

- **3D star map** — a rotatable/orbitable projection using real ESI starmap coordinates, with a 2D⇄3D toggle.
- **Orbiting pilots** — render each pilot as their ship bracket circling the system node, colored by standing, with hover cards for corp/alliance and live updates.
- **Route visualization** — draw and follow the path from live location to a set destination, with a toggle for suspected hostile inbound routes.
- **A full standings spectrum** — replace the current binary blue/red with terrible → bad → neutral → blue → excellent tiers and a dedicated red watchlist.
- **Performance passes** for animating many systems at once (freezing distant orbits, capping active animations).

---

## AI Assistance

This project was built with AI assistance (Anthropic's Claude) used as a pair programmer to accelerate implementation. I want to be transparent about that, and equally clear about what I owned:

**What I brought:** the entire concept and the domain expertise it depends on (EVE mechanics, nullsec intel workflows, ship roles, coalition politics), all product and design decisions, the requirements for every feature, the real data used to test them, and all of the game-side integration and verification — registering the ESI application, wiring and debugging SSO, deploying to Cloudflare, and confirming in-game behavior like live waypoint-setting.

**Where AI helped:** translating those requirements into code quickly, drafting UI, and iterating on implementations under my direction. I reviewed, tested, corrected, and integrated the output — including catching correctness issues (a broken intel parser, an OAuth redirect mismatch) and making the judgment calls on architecture and features.

I treat AI the way I'd treat any modern development tool: it raised my throughput, but the design thinking, domain modeling, testing, and final responsibility for the result are mine.

---

## Disclaimer

VOID LEDGER is an unofficial, fan-made tool. EVE Online and all related trademarks, logos, and assets are the property of **CCP hf.** This project is not affiliated with or endorsed by CCP. The in-game ship-class icons referenced in this tool are original SVG recreations, not CCP asset files. It uses publicly documented third-party APIs (EVE ESI, zKillboard) in accordance with their terms.

---

*Built by [AstroDarien2336](https://github.com/AstroDarien2336).*
