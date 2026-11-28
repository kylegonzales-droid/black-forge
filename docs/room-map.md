# Room map

Sauron (the main session, defined in `CLAUDE.md`) opens one door at a time and sends a single scoped handoff through it (`templates/handoff.md`). It validates each returned record — status `ok`, a decision the gate allows — before opening the next door. It never autoruns.

## Dungeon map

```mermaid
flowchart TD
    SRC["Selected source or skill"] --> D["Sauron · scope one run"]
    D -->|T0 · look first| SC["Scryer · surface recon"]
    SC -->|T0b · first impression| AE["Aegis · preflight check"]
    AE -->|clear| N["Nightseer · map and risk"]
    AE -->|halt| B["Alioth · Bin"]
    AE -.->|HALT · watches every later handoff| N
    AE -.->|HALT| R
    AE -.->|HALT| A
    AE -.->|HALT| G
    AE -.->|HALT| F
    AE -.->|HALT| W
    AE -.->|HALT| S
    AE -.->|HALT| O
    N -->|T1 · scoped order| R["Relic Hunter · key files"]
    R -->|T2 · map and references| A["Anatomist · mechanism"]
    A -->|T3 · minimal source evidence| G{"Arbiter · benefit, licence, safety"}
    G -->|T4 · decision card| Gd{ }
    Gd -->|T5a · reject reason| B["Alioth · Bin"]
    Gd -->|T5b · approved scope| F["Forgemaster · small adaptation"]
    F -->|T6 · branch and diff| W["Warden · review"]
    W -->|T7 · review result| S["Scorekeeper · measured comparison"]
    S -->|T8a · one bounded revision| F
    S -->|T8b · evidence and metrics| O["The Oracle · taste and product fit"]
    O -->|Veto · reject this asset| B
    O -->|Pass · exact useful slice| V["Vaultkeeper · approved asset"]
    O -.->|Private counsel · current session only| D
    O -.->|No skill · rejection note only| C["Chronicler · lessons"]
    O -.->|Approved lesson, symmetric to the rejection note| C
    O -.->|Precise scope, not approval| I["Riftkeeper · product PR"]
    B -->|T9 · rejection lesson| C
    V -->|T9 · reusable lesson| C
    C -->|T11| E1["Run ends — next source needs explicit dispatch"]
    V -.->|ship request only, separate from this cycle| I
    I --> P["Chosen AI product"]
    E1 -.-> D
```

`riftkeeper` is reached only via a dotted, separate-request edge from the Vault — a `ship` request the user issues later, explicitly, never automatically as the next step after `vaultkeeper` in the same cycle. This was confirmed again, not assumed, after a later flowchart drew `Vaultkeeper → Riftkeeper → run ends` as if it were one unbroken cycle: it stays a deliberate two-step gate — Vaultkeeper approving is where *this* cycle ends (`T11`, back to Sauron, waiting for the next chosen source), and Riftkeeper only ever runs from a Vault-approved entry on its own later invocation. The `T8a` revision edge (Scorekeeper → Forgemaster) and the equivalent one implied at Warden are real and stay: each gets exactly one bounded revision before a second failure is final — also reconfirmed, since a later, simplified flowchart omitted them without saying to remove them. The dotted edges out of the Oracle are bounded, addressed notes, not new gates: Sauron relays them unchanged to exactly the room named, never to any other room. The dotted `HALT` edges out of Aegis mean it can be re-consulted from any of those handoffs, out of the normal order, not that it runs there every time. Every solid edge fires within the same cycle.

**Tunnel numbering is unchanged from before Scryer and Aegis existed**, so any earlier handoff or doc reference still reads correctly: `T1`–`T11`, `T5a`/`T5b`, `T8a`/`T8b`, `FIT` and `COUNSEL` keep their original meaning. Scryer and Aegis's preflight step only added two new tunnels ahead of them, `T0` and `T0b`; Aegis then hands Nightseer the scoped order over the existing `T1`, exactly as Sauron used to.

## Rooms

| Room | Agent | Job | Tools | Writes |
|---|---|---|---|---|
| the Scrying Pool | `scryer` | First look at the source — reachability and reputation, nothing deeper | web, read | nothing |
| the Bastion | `aegis` | Standing guardian — clears preflight, watches every later handoff, can halt at any point | web, read | nothing (Sauron records a brief audit line) |
| Watchtower | `nightseer` | Map source, pin commit, licence, risks — may recommend reject | web, read | nothing |
| Excavation | `relic-hunter` | Fetch only relevant files at the pinned commit — may recommend reject | web, read | nothing |
| Dissection Table | `anatomist` | Explain the mechanism, isolate the portable core — may recommend reject | web, read | nothing |
| Tribunal | `arbiter` | Decides: benefit, licence, safety, fit — gates the rebuild | web, read | nothing |
| the Bin | `alioth` | Reject and record why | read, write | `bin/` |
| Forge | `forgemaster` | Adapt the approved idea into our architecture (the rebuild) | read, write, bash (own files only) | `runs/<id>/asset/` |
| Ward | `warden` | Security and licence review of the built asset — can block unsafe work outright | web, read | nothing |
| Scales | `scorekeeper` | Quality, time, tokens, cost vs baseline — requires measured improvement | read, write, bash (own files only) | `runs/<id>/benchmark.md` |
| the Sanctum | `oracle` | Taste, fit and veto — advises Sauron privately, keeps only the useful slice | read | nothing (Sauron records a brief audit line) |
| the Vault | `vaultkeeper` | Record approved assets, log product PRs — accepts only a technical pass **plus** the Oracle's fit pass | read, write, bash (`git mv`) | `vault/` |
| the Chronicle | `chronicler` | Save one concise lesson — win, fit rejection or security halt, never a vetoed or halted skill | read, write | `chronicle/` |
| Rift | `riftkeeper` | Open a targeted, reviewable product PR for the Oracle's named slice — never merges | read, write, bash | product repo branch |

`web` = WebFetch/WebSearch. Research and review rooms (the Scrying Pool, the Bastion, Watchtower, Excavation, Dissection Table, Tribunal, Ward, the Sanctum) are read-only: no write or shell tools. Warden reviews the *built* asset for security and licence problems; Aegis is the standing guardian over the whole route, including the source itself before anything is built.

## Tunnel key — one scoped handoff record per door

| Tunnel | From → To | Carries |
|---|---|---|
| T0 | Sauron → Scryer | look first |
| T0b | Scryer → Aegis | first impression |
| — | Aegis → Nightseer (`clear`) or Alioth (`halt`) | preflight decision |
| T1 | Aegis (cleared) → Nightseer | scoped order |
| T2 | Nightseer → Relic Hunter | map and references |
| T3 | Relic Hunter → Anatomist | minimal source evidence |
| T4 | Anatomist → Arbiter | decision card |
| T5a | Arbiter → Alioth | reject reason |
| T5b | Arbiter → Forgemaster | approved scope |
| T6 | Forgemaster → Warden | branch and diff |
| T7 | Warden → Scorekeeper | review result |
| T8a | Scorekeeper → Forgemaster | one bounded revision |
| T8b | Scorekeeper → Oracle | evidence and metrics |
| FIT | Oracle → Alioth (`veto`) or Vaultkeeper (`pass`) | the product-fit decision and, on a pass, the one named minimal slice |
| COUNSEL | Oracle ⇄ Sauron only | private product judgement, this session only — never a file; only the `pass`/`veto` decision and a brief reason are recorded, as `Gate: oracle` in `decision.md` |
| HALT | any room after preflight ⇄ Aegis, then → Alioth on `halt` | a security-relevant finding, re-checked out of the normal order; overrides an Oracle `pass` |
| T9 | Alioth or Vaultkeeper → Chronicler | a rejection lesson (never register a vetoed or halted technique as reusable) or a reusable lesson from a win |
| T10 | Vaultkeeper → Riftkeeper | only the Oracle-approved slice and target — `ship` request only |
| T11 | Chronicler → Sauron | memory; next selected source only |

Each handoff names its tunnel in the `order` field. A room only ever exits through its own tunnels — it cannot jump to a later room, instruct another room to ignore Sauron, or merge a PR.

## First candidate: ComfyUI + Wan2.2 5B

```mermaid
flowchart TD
    C["Blackforge candidate: ComfyUI + Wan2.2 5B"] --> G{"Licence, safety and hardware gate"}
    G -->|Pass and measured locally| A["AI Content Agent visual router adapter"]
    G -->|Fail| B["Bin + lesson"]
    A --> L["Local ComfyUI workflow"]
    L --> M["Wan2.2 5B hero shot"]
    M --> Q["Direction, captions, render and QA"]
    A --> F["Existing footage fallback"]
    F --> Q
```

See `docs/first-candidate.md` for the record: pinned sources, the AI Content Agent integration point (read-only research only, nothing edited there), and what is proposed versus verified. When this candidate actually runs, Aegis will clear it at preflight, and the Oracle will judge it against `docs/taste.md`.

## Live view

`desktop/` is an independent local desktop app (PySide6 + Qt Quick/QML — not a browser page) that renders this map from real `runs/<id>/events.jsonl` files (once a real cycle has produced one) or from a clearly labelled demo replay. It does not run cycles — see `desktop/README.md`.

## Where things live
```
CLAUDE.md                     Sauron: rules, command authority, dispatch
.claude/agents/                the fourteen agents
.claude/skills/blackforge-run/ the /blackforge-run procedure
.claude/settings.json          deny rules: gh pr merge
schema/                        run-event.schema.json — the desktop app's event format
templates/                     handoff, candidate, decision, benchmark
runs/                          the one in-flight cycle (empty between cycles) and its events.jsonl
bin/                           rejected candidates, one short file each
vault/                         approved assets, with records, scope and NOTICE
chronicle/                     one concise lesson per cycle, win, fit rejection or security halt
docs/                          this map, the workflow, taste, events, the first candidate
desktop/                       the local desktop app (PySide6 + QML) — see desktop/README.md
```
